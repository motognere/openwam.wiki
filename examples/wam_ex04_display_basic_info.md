## ex04_display_basic_info --- 终端显示信息

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex04_display_basic_info
./ex04_display_basic_info
```

本例程主要介绍了一些系统输出的消息，结合libcurses库(参考[文档](./wam_ex04_display_basic_info.assets/libcurses.md))实现了在控制端屏幕进行打印。

### 2. 相关函数说明

```c++
systems::Wam<DOF>& wam;
```

system中的Wam类声明了许多接口，用户可以通过这些接口实现对wam状态的了解。

如需了解Wam中其他类及其成员函数，[libbarrett_classes图](./wam_ex04_display_basic_info.assets/libbarrett_classes.png)中列出了libbarrrett中出现的各个类及其成员函数，用户可以根据自己实际需求进行查阅和使用。

```mermaid
graph LR
A(Wam)
A --> A01["trackReferenceSignal()"]
A --> A02["getHomePosition()"]
A --> A03["getJointTorques()"]
A --> A04["getJointPositions()"]
A --> A05["getJointVelocities()"]
A --> A06["getToolPosition()"]
A --> A07["getToolVelocity()"]
A --> A08["getToolOrientation()"]
A --> A09["getToolPose()"]
A --> A010["getToolJacobian()"]
A --> A10["gravityCompensate()"]
A --> A11["getEmMutex()"]
A --> A12["getLowLevelWam()"]
A --> A13["...."]
```

