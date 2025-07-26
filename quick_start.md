# 快速开始

## 关节定义

WAM有4自由度和7自由度两个版本，WAM本体的外观上带有"J1, J2 .."这样的标识，标识同时指明了正负转向的方向。WAM本体上还可以看到“M1, M2 ..”这样的标识，标明了电机所在的位置。

对于4自由度版本，*M1*电机控制WAM的*J1*关节（肩关节的偏航），位于WAM的底座内部。通过绳驱差分装置，*M2*和*M3*电机共同控制*J2*关节（肩关节的俯仰）和*J3*关节（肩关节的滚动）。*M4*电机控制*J4*（肘关节），位于*M2*电机的上方。7自由度版本比4自由度多三个电机，通过类似的绳驱差分装置*M5*和*M6*电机共同控制*J5*关节（腕关节的偏航）和*J6*关节（腕关节的俯仰）。*M7*电机控制*J7*（腕关节的滚动）。

![](quick_start.assets/wam_joints.png)

![](quick_start.assets/wam_motors.png)

WAM的*J1*关节的底座包含了机器人控制器，省去了控制电柜和较长的连接线缆，用户也可以外接性能更强大的自主控制器。WAM的电机与驱动集成一体，高功率密度的Puck微型驱动器包含了编码器、功率放大器和控制单元，内部连线简洁。

## 安装要求

WAM需要1米的工作半径，通常水平安装在WAM三角支架上。

![](quick_start.assets/image3.png)

需要在支架底部放置20公斤重物使WAM在运动过程中也能达到稳固。

![image-20210207114420415](quick_start.assets/image-20210207114420415.png)



## 控制器连接

WAM可以由内部PC或外部高性能PC来对其运动进行控制。内部PC带有无线路由器（但仅适用于基本演示），连接无线网络的SSID为“WAM_<序列号>”。日常开发推荐使用有线组成以太网局域网，对于使用单独PC运行视觉和抓取的应用来说会比较方便（如下图）。局域网可以使用路由器（开启DHCP功能）为WAM控制器自动分配IP地址，但考虑到周期性的IP地址重询可能会影响到WAM的实时性，因此推荐局域网使用静态IP地址。每台WAM的默认出厂IP地址为192.168.<序列号>.100，这个地址已写入WAM控制器的/etc/network/interfaces文件，用户可以修改这个文件来改变WAM的默认IP地址。

WAM兼容的灵巧手产品可通过CAN通讯与内部或外部PC连接，第三方的夹爪只能通过RS485转USB与外部PC连接。用于可以使用在同一网络内的笔记本通过SSH（如在Windows中使用PuTTY）登录到任一台PC进行操作。

![image-20210207114928545](quick_start.assets/image-20210207114928545.png)

如不知道WAM内部PC的IP地址，可使用“wamdiscover”来找到网络中的WAM PC及其IP地址。

![image-20210207115525777](quick_start.assets/image-20210207115525777.png)    ![image-20210207115531770](quick_start.assets/image-20210207115531770.png)

"wamdiscover"的Windows版本：[下载地址](http://git.estun.com:8085/Li/open-wam/-/blob/master/tools/wamdiscover.exe)

"wamdiscover"的Linux版本：[下载地址](http://git.estun.com:8085/Li/open-wam/-/blob/master/tools/wamdiscover.py)

默认的WAM内部PC登录信息为：

- 用户名：robot
- 密码：WAM

如果使用WAM内部PC，WAM控制软件Libbarrett是已经安装好的。因此，

- 所有配置数据都保存在/etc/barrett/；
- 标定数据保存在/etc/barrett/calibration_data/；

例如，7自由度WAM的默认Home位置保存在了这个文件：/etc/barrett/calibration_data/wam7w/zerocal.conf。

如果使用外部PC，需要用户自己配置系统并安装Libbarrett，具体请参见"WAM开发环境搭建"。

## 操作面板

WAM开箱后带有一个48V电源、一个显示面板、一个控制面板。确保两个面板上的红色的紧急停止按钮都是旋起的。打开48V电源，上电后通常显示低压报警，这是正常的，当WAM进入Idle状态时会被清除。同时按下Shift+Idle两个按钮，报警清除，由于控制环路中没有运行的节点，因此此时会有心跳的报警，也是正常的。在运行程序前需完成下面“运行前准备”的部分，按程序提示按下Shift+Activate时将启动程序。

![wam_panels](quick_start.assets/wam_panels.png)

## 运行前准备

当电源打开，WAM进入等待状态后，如果是第一次运行WAM，还需要完成以下三个步骤：

1. 手动将WAM放置到默认的Home位置（如下图，注意M6和M7电机在同一侧）：

   ![image-20210207120134957](quick_start.assets/image-20210207120134957.png)

2. 运行零位标定程序：

   通过SSH远程登录到WAM控制器，运行下面命令，

```bash
$ bt-wam-zerocal
```

   按程序提示完成操作，详细请参阅"WAM零位标定"。

3. 运行重力标定程序。

   通过SSH远程登录到WAM控制器，运行下面命令，

```bash
$ bt-wam-gravitycal
```

   按程序提示完成操作，详细请参阅"WAM重力补偿"。

## 运行例程

以上准备工作完成之后，用户可以运行例程。“WAM入门例程”一节提供了WAM的一些例程。以示教为例，

```bash
$ cd libbarrett_examples
$ cmake . (cmake <space> <period>)
$ make ex08_teach_and_play
$ ./ex08_teach_and_play
```

重力补偿已经启动，此时WAM可以悬浮在空中由用户任意拖动。按程序提示，按回车健开始示教轨迹，程序会以500Hz频率记录关节位置。再次按回车结束示教。最后按回车，WAM回放之前的示教轨迹。