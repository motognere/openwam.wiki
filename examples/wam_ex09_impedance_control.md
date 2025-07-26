### ex09_torque_control --- WAM阻抗控制

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex09_torque_control
./ex09_torque_control
```

### 2. 相关函数说明

ex09实现的是对WAM的力控制的例程。
在这个例子中，首先新建J1Spring类，由于存在如下的继承关系，J1Spring其实就是一个小的“system”模块（system类的介绍参见[文档](./wam_system_class.md)）。在和其他模块连接之后，其定义的operate()函数将在实时线程中运行。

```mermaid
classDiagram
	SingleIO <|-- J1Spring
	System <|-- SingleIO
	SingleInput <|-- SingleIO
	SingleOutput <|-- SingleIO
	Conversion <|-- SingleIO
	
	class J1Spring{
		# double center, gain
		jt_type jt
		double theta 
		# virtual void operate()	
	}
```
J1Spring类的输入是关节位置，输出是关节转矩。

```mermaid
graph LR
	in(jp_type)-->j1s-->out1(jt_type)
```

进入到wam_main()函数（在wam_main()运行之前，已经有一些代码在真正的主函数main()中运行了，详细介绍参见[文档](./wam_main_overhead.md)），因此函数变量如`ProductManager& pm`和`systems::Wam<DOF>& wam`都已经定义过了。这个例子的wam_main()函数的流程图就比较简单了，如下所示。

```mermaid
graph TD
id1(L52,开启重力补偿)-->id2(L58,建立J1Spring对象j1s)
id2-->id3(L59,连接wam.jpOuput和j1s的输入j1s.input)
id3-->id4("L60,跟踪j1s的输出,wam.trackReferenceSignal(j1s.output)")
```

这里j1s.output是jt_type类型的。根据wam-inl.h L127可知，j1s.output直接当做输出转矩指令连接到supervisoryController.output。

最后我们介绍一下J1Spring类中在operate()中实现的功能。center初始化为J1的初始位置。theta为J1当前的实时位置，是从wam.jpOutput读来的。弹簧增益系数gain，初始化为10。如果当前位置小于初始位置，则j1轴输出给定转矩为0，要不然j1轴输出转矩为(center - theta) * gain。





### ex09_torque_control --- WAM关节力位混合控制

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex09_torque_control
./ex09_torque_control
```

&emsp; &emsp;  本例程演示的是关节1的力位混合控制，通过关节1每一个时刻的关节角与初始的关节角进行差值计算，将误差乘以一个转换到扭矩的常系数，实现了偏差越大给的反向力越大。

### 2. 实现流程说明

&emsp; &emsp;  本例程通过继承“system”系统模块新建了一个J1Spring系统类，其属于单输入单输出系统，系统的输入为WAM当前的关节角，通过比较与关节1初始角度差值，输出一个基于误差比例输出的反向扭矩(比例控制)。其系统链路如下图所示：

<div align="center">
```mermaid
graph LR
	in(wam.jpOutput)-->system::j1s-->out1(wam.trackReferenceSignal)
```
</div>


### 3.相关函数

&emsp; &emsp;  进入到wam_main()函数（在wam_main()运行之前，已经有一些代码在真正的主函数main()中运行了），因此函数变量如`ProductManager& pm`和`systems::Wam<DOF>& wam`都已经定义过了。这个例子的wam_main()函数的流程图就比较简洁，如下所示。

<div align="center">
```mermaid
graph TD
id1(开启重力补偿)-->id2(L58,建立J1Spring对象j1s)
id2-->id3(连接wam.jpOuput和j1s的输入j1s.input)
id3-->id4("跟踪j1s的输出,wam.trackReferenceSignal(j1s.output)")
```
</div>

**``J1Spring``系统的主要功能(operate()函数)**

&emsp; &emsp;  该系统的实现函数比较简单，比较输入的关节1角度与初始的关节角度进行差值计算，将误差乘以一个转换到扭矩的常系数，实现了偏差越大给的反向力越大。

```c++
virtual void operate() 
{
    theta = this->input.getValue()[J_IDX];
	if (theta < center)
    {
        jt[J_IDX] = 0.0;
	} else {
		jt[J_IDX] = (center - theta) * gain;
	}
	this->outputValue->setData(&jt);
}
```

