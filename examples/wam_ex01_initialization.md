## ex01_initialize_wam ---- WAM初始化

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex01_initialize_wam
./ex01_initialize_wam
```

本例程主要介绍了如何初始化wam，并通过控制面板去激活机械臂。从而允许机器人应用扭矩，然后命令 WAM 对其所有关节应用零扭矩，因此用户可轻松的拖动wam机械臂。但是需要注意的是机械臂在使用前需要做好零位校正和重力校正，不然的机械臂可能会出现下落的情况。如果WAM的重力分布改变了（例如，在末端附加了一个执行器），请运行`bt-wam-gravitycal`程序重新标定，使重力补偿准确运行。另外，重力补偿和标定程序基于的前提条件是WAM已经准确的在零位置上，因此在标定之前要先运行零位标定程序`bt-wam-zerocal`。

### 2. 相关函数说明

主函数：

```c++
int wam_main(int argc, char** argv, ProductManager& pm, systems::Wam<DOF>& wam) 
{
	// The WAM is now Shift-activated and applying zero torque with a loop-rate of 500Hz.
	pm.getSafetyModule()->waitForMode(SafetyModule::IDLE);//等待用户按下shift+idle
	return 0;
}
```

wam_main()函数会对系统进行初始化，主要包含唤醒bus上面所有的puck电机、利用校准的零位偏差和重力误差进行补偿等。

这个例子只是初始化ProductManager类对象pm，等待用户在控制面板按下shift+idle，其他什么都不做。

```mermaid
graph TD
id1["调用pm.getSafetyModule()从pm对象获得指向SafetyModule对象的指针sm"] --> id2["调用SafetyModule::waitForMode 等待用户在控制面板按下shift+idle"]
```
