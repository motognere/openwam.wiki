## ex06_realtime_move
## ex06_realtime_move --- WAM实时移动

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex06_realtime_move
./ex06_realtime_move
```

本例程自定义了一个系统类CpCircle，并调用了libbarrett库中的RateLimiter和Ramp系统类，分别实现利用相对关节角度控制和末端工具在笛卡尔空间的圆形轨迹跟踪。

### 2. 相关函数说明

主函数框架如下：

```mermaid
graph TD
A[System::Ramp time]-- output -- input --> B[JpCircle<DOF> jpc]
B -- output -- input -->C["systems::RateLimiter<jp_type> jp_rl"]
C -- output--> D["wam.trackReferenceSignal()"]
```


&emsp; &emsp;  本例程主要介绍了利用Ramp时钟系统实现实时控制的方法，显示了实时控制系统中WAM分别在关节空间(沿基座z方向)和笛卡尔空间(x-y平面)内沿圆边缘的实时运动。

### 2. 流程说明

&emsp; &emsp;  本例程定义了以下几个子系统：

- system::Ramp time：时钟输出系统

- JpCircle<DOF> jpc：一个计算关节坐标系下关节3和关节4角度随时间变化的系统

- CpCircle cpc：一个计算笛卡尔坐标系下随时间变化的空间位置的自定义系统

- systems::RateLimiter<jp_type> jp_r: 该系统会可以设置各个关节的最大运动速度，通过获取系统运行周期就可以设置每个运行周期各个关机的最大运动步长了。

&emsp; &emsp;  各个子系统关系如下，其中``wam.trackReferenceSignal()``只能追踪一种系统，无法做到同时在关节空间和笛卡尔空间的轨迹跟随。

![image-20211119102123920](./example.assets/ex6_02.jpg)

### 3. 函数说明

&emsp; &emsp;  主函数如下:

```c++
int wam_main(int argc, char** argv, ProductManager& pm, systems::Wam<DOF>& wam) 
{
	BARRETT_UNITS_TEMPLATE_TYPEDEFS(DOF);
	wam.gravityCompensate();	//重力补偿

	int a=10,b=2;
	int c = add(a,b);
	const double TRANSITION_DURATION = 0.5;  // 单位:seconds
	const double JP_AMPLITUDE = 0.4;  		// 单位:radians
	const double CP_AMPLITUDE = 0.1;  		// 单位:meters
	const double FREQUENCY = 1.0;  			// 单位:rad/s

	//Rate Limiter
	jp_type rt_jp_cmd;
	systems::RateLimiter<jp_type> jp_rl;//此处定义了一个RateLimiter类型的system,用于对参数限幅
	const double rLimit[] = {1, 1, 1, 1, 1, 1, 1};//设置关节移动的最大速度为 1 m/s
	for(size_t i = 0; i < DOF; ++i)
		rt_jp_cmd[i] = rLimit[i];

	jp_type startPos(0.0); // 设置起始位置(依赖于机械臂的类型和配置)
	if (DOF > 3) 
    {
		// WAM
		startPos[1] = -M_PI_2;
		startPos[3] = M_PI_2 + JP_AMPLITUDE;
	} else if (DOF == 3) 
    {
		//Proficio
		jp_type temp = wam.getJointPositions();
        //检查Proficio配置。目前，没有硬件支持来确定 Proficio 配置。但是，假设用户已根据机器上报的状态进行判断，通过第3关节的角度进行确定配置。
        //第3关节角范围若在 [0.12， 2.76]则为右配置的Proficio； 第3关节角范围若在[-2.76， -0.12] 则为左配置的Proficio。
		if (temp[2] < 0) {
			// left configuration
			startPos[2] = -1.25 + JP_AMPLITUDE;
		} else {
			// right configuration
			startPos[2] = 1.25 + JP_AMPLITUDE;
		}
	} else {
		std::cout << "Error: No known robot with DOF < 3. Quitting." << std::endl;
		// error
		return -1;
	}

	systems::Ramp time(pm.getExecutionManager(), 1.0);//定义一个Ramp类型的system,该系统的作用是趋近目标


	printf("Press [Enter] to move the end-point in circles using joint position control.");
	waitForEnter();

	wam.moveTo(startPos);//移动到初始位置
	//为jp_rl系统设置当前关节角和关节角速度限制
	jp_rl.setCurVal(wam.getJointPositions());
	jp_rl.setLimit(rt_jp_cmd);

	JpCircle<DOF> jpc(startPos, JP_AMPLITUDE, FREQUENCY);//用户定义system的声明和初始化

	systems::connect(time.output, jpc.input);//设置time系统的输出作为jpc系统的输入
	//Enforces that the individual joints move less than or equal to the above mentioned rate limit
	systems::connect(jpc.output, jp_rl.input);//设置jpc系统的输出作为jp_rl系统的输入
	wam.trackReferenceSignal(jp_rl.output);//将jp_rl系统的输出作为目标对象进行轨迹跟踪
	time.smoothStart(TRANSITION_DURATION);//开启time系统

	printf("Press [Enter] to stop.");
	waitForEnter();
	time.smoothStop(TRANSITION_DURATION);//关闭time系统
	wam.idle();
    
	printf("Press [Enter] to move the end-point in circles using Cartesian position control.");
	waitForEnter();
	//下面描述了在笛卡尔空间相对末端工具的圆形轨迹跟踪，具体实现与上面的类似
	wam.moveTo(startPos);//移动到初始位置
	CpCircle cpc(wam.getToolPosition(), CP_AMPLITUDE, FREQUENCY);

	time.reset();//重置系统system，相当于在上述基础上将time类进行重新定义和输入/输出绑定
	systems::connect(time.output, cpc.input);
	wam.trackReferenceSignal(cpc.output);
	time.smoothStart(TRANSITION_DURATION);

	printf("Press [Enter] to stop.");
	waitForEnter();
	time.smoothStop(TRANSITION_DURATION);
	wam.idle();

	printf("Press [Enter] to return home.");
	waitForEnter();
	wam.moveHome();
	wam.idle();

	// Wait for the user to press Shift-idle
	pm.getSafetyModule()->waitForMode(SafetyModule::IDLE);
	return 0;
}
```

#### 3.1 Ramp(时钟类)

```c++
Ramp::Ramp(ExecutionManager* em, double slope, const std::string& sysName)
```

&emsp; &emsp;  该系统初始化需要赋予参数：1.ExecutionManager: 执行管理器指针	2. slope: 增益系数gain

##### 3.1.1 start() 和 smoothStart()函数

&emsp; &emsp;  这两个函数都是用于触发系统的输出，区别的地方在于是否是一个平滑输出，start()函数是将增益直接赋值，而smootStart()函数是通过多项式进行叠加，增益慢慢提升，因而其输出会更加稳定。

```c++
inline void Ramp::start() {
	BARRETT_SCOPED_LOCK(getEmMutex());
	curGain = finalGain = gain;
}
```

&emsp; &emsp;  将当前``curGain``和``finalGain``设置为相同值，

```c++
inline void Ramp::smoothStart(double transitionDuration) {
	finalGain = gain;
	setCurvature(transitionDuration);
}
```

​		设置``finalGain``增益，其中``setCurvature`` 用于设置输出的变化曲率

```c++
inline void Ramp::setCurvature(double transitionDuration) {
	assert(transitionDuration > 0.0);
	BARRETT_SCOPED_LOCK(getEmMutex());// curvature is written and read in operate(), so it needs to be locked.
	curvature = (finalGain - curGain) / transitionDuration;
}
```

##### 3.1.2 stop() 和 smoothStop()函数

&emsp; &emsp;  与上述的关系类似，stop()是直接将增益输出为0，而smootStop()则慢慢地将增益降低至0，因而输出会缓慢地减少到0.

```c++
inline void Ramp::stop() {
	// curGain is written and read in operate(), so it needs to be locked.
	BARRETT_SCOPED_LOCK(getEmMutex());
	curGain = finalGain = 0.0;
}
```

将系统的``curGain``和``finalGain``设置为0，系统的输出就会保持不变，不再增长。

```c++
inline void Ramp::smoothStop(double transitionDuration) {
	finalGain = 0.0;
	setCurvature(transitionDuration);
}
```

&emsp; &emsp;  将``finalGain``设置为0，并重新设置输出的变化曲率

##### 3.1.3 reset()函数

&emsp; &emsp;  将系统的输出设置为0

```c++
inline void Ramp::reset() {
	setOutput(0.0);
}
```

##### 3.1.4 operate()函数

```c++
void Ramp::operate() {
	if (isRunning()) {
		if (curvature != 0.0) {
			curGain += T_s * curvature;
			if ((curvature > 0.0  &&  curGain >= finalGain)  ||
				(curvature < 0.0  &&  curGain <= finalGain)) {
				curvature = 0.0;
				curGain = finalGain;
			}
		}
		y += T_s * curGain;
	}
	outputValue->setData(&y);
}
```

&emsp; &emsp;  缓慢增长式的增益，实现方法如下:

$$
curGain = 0 + c*t + c*t^2 + ... + c*t^n
$$

&emsp; &emsp;  当当前的增益值小于最终的增益时，增长会停止，并保持与finalGain一致。

&emsp; &emsp;  输出

$$
y = y0 + curGainv*t + curGain*t^2 + ... + curGain*t^n
$$

&emsp; &emsp;  Ramp类其子成员函数如下：

![image-20211119155844153](./example.assets/ex06_01.jpg)


#### 3.2 WAM::trackReferenceSignal()

&emsp; &emsp;  此函数属于模板函数，其作用是追踪输入信号，用户的输入信号可以为关节角、TCP位置、姿态、位姿和空间力等，系统会根据输入的数据类型选择不同的控制器，利用PID控制器实现对输入信号的跟踪效果。
