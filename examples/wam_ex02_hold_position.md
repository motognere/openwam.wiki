## wam_ex02_hold_position --- 保持WAM固定位姿

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex02_hold_position
./ex02_hold_position
```

本例程主要演示了利用wam实现机械臂不同状态下的位姿保持，初始时用户可以将wam拖动到一个位置，在此基础上可以选择以下几种方式来保持位姿：

- 保持固定的关节位置
- 保持固定的末端位置（工具位置）
- 保持固定的末端朝向（工具姿态）
- 保持固定的末端位置和朝向(工具位姿)
- 重力补偿下的零力拖动

当位置、姿态只固定其中一个的时，用户仍可以移动机械臂，WAM会始终保持在当前指定的位置或姿态。若位姿均固定的时候则机械臂是无法移动的。

### 2. 相关函数说明

主函数：

```c++
int wam_main(int argc, char** argv, ProductManager& pm, systems::Wam<DOF>& wam) 
{
	wam.gravityCompensate();//重力补偿
	printMenu();
	std::string line;
	bool going = true;
	while (going) 
    {
		printf(">>> ");
		std::getline(std::cin, line);
		switch (line[0]) 
        {
		case 'j':
			printf("Holding joint positions.\n");
			wam.moveTo(wam.getJointPositions());
			break;
		case 'p':
			printf("Holding tool position.\n");
			wam.moveTo(wam.getToolPosition());
			break;
		case 'o':
			printf("Holding tool orientation.\n");
			wam.moveTo(wam.getToolOrientation());
			break;
		case 'b':
			printf("Holding both tool position and orientation.\n");
			wam.moveTo(wam.getToolPose());
			break;
		case 'i':
			printf("WAM idled.\n");
			wam.idle();
			break;
		case 'q':
		case 'x':
			printf("Quitting.\n");
			wam.moveHome();
			going = false;
			break;

		default:
			if (line.size() != 0) {
				printf("Unrecognized option.\n");
				printMenu();
			}
			break;
		}
	}
	wam.idle();
	// Wait for the user to press Shift-idle
	pm.getSafetyModule()->waitForMode(SafetyModule::IDLE);
	return 0;
}
```

这个例子会先开启重力补偿，实时计算每个关节输出的力使WAM固定在某一位置。重力补偿可防止WAM坠落，通常与其他控制策略结合使用，因此应该在WAM控制程序开始的时候就保持一直开启。当然，你也可以尝试没有重力补偿的时候WAM的响应是什么样。

如果WAM的重力分布改变了（例如，在末端附加了一个执行器），请运行`bt-wam-gravitycal`程序重新标定，使重力补偿准确运行。另外，重力补偿和标定程序基于的前提条件是WAM已经准确的在零位置上，因此在标定之前要先运行零位标定程序`bt-wam-zerocal`。

默认的配置文件假设WAM是在标准水平姿态（即4个安装孔的所在平面是水平的），如果WAM安装在不同的平面，请在配置文件中调整"world_to_base”的线性变换。

运行此例子后，屏幕出现功能菜单，在输入选择之前可将WAM人工拖动到任意位姿保持固定，再输入要选择的保持功能。

```mermaid
graph TD
    id0(开启重力补偿)
    id1(打印位置保持功能菜单)
    id2{{选择模式}}
    id31(保持关节位置)
    id32(保持工具位置)
    id33(保持工具姿态)
    id34(保持工具位姿)
    id35(其他)
    id36(退出)
    id4("调用wam.moveTo()")
    id5("调用wam.idle()")
    id6("调用wam.home()")
    id7("调用wam.idle()")

    id0-->id1
    id1-->id2
    id2-- j -->id31-->获取关节位置-->id4
    id2-- p -->id32-->获取工具位置-->id4
    id2-- o -->id33-->获取工具姿态-->id4
    id2-- b -->id34-->获取工具位姿-->id4
    id2-- q/x -->id36-->id6-->id7-->等待用户按下shift+idle
    id2-->id35-->id5
```

可以发现虽然选择的操作不同，但是最终都是指向的``wam.moveto()``函数，``wam.moveTo()`` 函数是重载函数，可以根据输入参数的类型自动选择其具体实现函数，具体是在``wam-inl.h`` 中定义的。

下面的视频展示了将WAM保持不动的例程：

- 保持末端工具姿态：[视频链接](http://git.estun.com:8085/Li/open-wam/-/blob/master/video_demo/hold%20cartesian%20ortn.mp4)

- 保持末端工具位置：[视频链接](http://git.estun.com:8085/Li/open-wam/-/blob/master/video_demo/hold%20cartesian%20pos.mp4)

- 保持WAM关节位置：[视频链接](http://git.estun.com:8085/Li/open-wam/-/blob/master/video_demo/hold%20joint%20pos.mp4)

函数``wam.idle()`` 是用于解除各个关节上的力矩控制的，解除后用户即可以实现WAM机械臂的零力拖动。