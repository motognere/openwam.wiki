### ex10_haptics --- WAM力反馈控制

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex10_haptics
#./ex10_haptics {remotehost} {kp} {kd}
./ex10_haptics 192.168.5.1 2000 5
```

与例程9类似，本例程主要演示的是WAM的基于末端工具空间位置的力反馈控制。本例程在空间构建了两个虚拟物体(球和正方体)，通过计算WAM末端位置与两个物体表面的相对位置，若两者之间的距离在2cm以内，则根据该距离进行PD控制，从而模拟WAM末端在接近物体的表面时会受到反向作用力，力方向由物体表面中心指向末端位置，用户可以调节Kp来设置力反馈的刚性，Kp越大阻力越大，Kd越大则力输出会更加流畅，但也会导致响应不灵敏。

### 2. 流程说明

本例程的系统框架如下，主要流程是通过根据当前WAM的末端位置与物体表面的距离大小进行PD控制。

![image-20220114150906831](./wam_ex10_haptics.assets/image-20220114150906831.png)

简易版的流程框图如下所示，这部分是在ex10_haptics.cpp中实现的，

![](./wam_ex10_haptics.assets/haptics.png) 模块ball是类HapticBall的对象，其初始化为中心在(0.4, -0.3, 0.0)，半径为0.2的一个球。

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L78

模块box是类HapticBox的对象，其初始化为中心在(0.35, 0.4, 0.0)，边长为0.3的正方体。

https://github.com/motognere/Aurora/blob/02e42a1b49b0867c7cd839c57c19f705de63f83b/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L79-L83

其继承了HapticObject类，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/include/barrett/systems/haptic_ball.h#L49

```mermaid
classDiagram
	HapticObject<|--HapticBall
	System<|--HapticObject
	SingleInput <|--HapticObject
	class HapticObject{
	+ Output<double> depthOutput
	# Output<double>::Value* depthOutputValue
	+ Output<cf_type> directionOutput
	# Output<cf_type>::Value* directionOutputValue
	}
	
	class HapticBall{
	+ setCenter()
	+ setRadius
	
	}
```

通过计算末端工具与球心的距离，判断是在球内部还是外部，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/include/barrett/systems/haptic_ball.h#L74

如果距离球体边界大于2cm，则输出的depthOutput和directionOutput均为0，如果小于2cm，则输出从末端工具指向球表面的单位向量作为directionOutput，depthOutput是末端工具到球面的距离，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/include/barrett/systems/haptic_ball.h#L88

模块comp是类PIDController的对象，其PD参数设置为kp=3000和kd=30，PID的反馈输入zero是一个常量0.0，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L97

将会给末端工具一个反向的作用力，若不在表面2cm附近范围内将不会受力，其工作流程如下图所示。

&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; ![image-20220325142143879](./wam_ex10_haptics.assets/image-20220325142143879.png)

### 3. 相关函数说明

本例程主要实现在ex10_haptics.cpp中，其头文件中声明的类暂时未使用，故此处不作详细阐述，下面主要针对主要实现函数进行解析。

#### 3.1 validate_args函数

https://github.com/motognere/Aurora/blob/02e42a1b49b0867c7cd839c57c19f705de63f83b/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L30-L48

此函数为入参判断，其中``argc`` 表示入参的数目，``argv``表示入参的char数组，根据顺序对``kp,kd,remoteHost`` 进行赋值，对应设置PD控制参数和UDP发送的末端位置数据去往的IP地址。

#### 3.2 Callback函数

 ``class Callback : public SingleIO<InputType, OutputType>`` 该系统是一个简易的回调函数，属于单输入单输出的系统，用户使用时只需要提供自定义好的回调函数，且函数入参为系统的输入即可；该类的优势是不需要用户去定义子系统，为用户提供了一个简单的回调系统。本例程也定义了两个系统，起作用分别是根据方向和距离提供不同增益的力，限制关节扭矩输出。

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L90

```c++
systems::Callback<boost::tuple<cf_type, double>, cf_type> mult(scale);
systems::Callback<jt_type> jtSat(boost::bind(saturateJt<DOF>, _1, jtLimits));
```

其中``scale()`` 函数是将方向与力相乘，从而得出施加在各个方向上的力大小，且函数返回为笛卡尔空间三个方向上的力大小，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L51

```c++
cf_type scale(boost::tuple<cf_type, double> t) {
	return t.get<0>() * t.get<1>();
}
```

 ``saturateJt`` 函数是一个关节扭矩限幅函数，若关节扭矩大于最大限幅则设置为最大限制扭矩，

https://vscode.dev/github/motognere/Aurora/blob/master/libbarrett-feature-2.0/examples/ex10_haptics.cpp#L56

```c++
template <size_t DOF>
typename units::JointTorques<DOF>::type saturateJt(const typename units::JointTorques<DOF>::type& x, const typename units::JointTorques<DOF>::type& limit) {
	int index;
	double minRatio;

	minRatio = (limit.cwise() / (x.cwise().abs())).minCoeff(&index);
	if (minRatio < 1.0) {
		return minRatio * x;
	} else {
		return x;
	}
}
```

 ``.cwise`` 是逐元素的操作，``maxCoeff()``和``minCoeff()``函数，可以通过设置可选参数，返回最大/小值的位置。

