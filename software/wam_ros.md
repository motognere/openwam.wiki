# WAM的ROS包

ROS的安装参见“WAM开发环境搭建”。
## 路径设置

将下面指令添加到 ~/.bashrc，这样每次启动新的terminal，catkin workspace的路径自动添加进系统。

```shell
source /opt/ros/kinetic/setup.sh
source /[catkin workspace]/devel/setup.bash
```

## 网络设置

将各个PC（如WAM控制器，AI视觉控制器，或其他检测用控制器）通过无线或有线连接到同一网络中（最好是有线），并将它们的IP设置到同一个网段，如192.168.99.XXX。WAM的IP默认为192.168.99.100。

如果使用虚拟机，首先更改计算机IP（使用NetTool等小工具对IP配置进行管理会比较方便），

![](wam_ros.assets/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202020-10-26%20110218.png)

在cmd中ping ROS主节点的IP地址，确保能ping通，

![](wam_ros.assets/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202020-10-26%20110457.png)

将虚拟机网卡修改为桥接模式，这样虚拟机与主机在网络中是并列存在的，如同局域网中存在了另一台计算机。

![](wam_ros.assets/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202020-10-14%20080009.png)

然后，设置虚拟机的虚拟网络编辑器,

![](wam_ros.assets/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202020-10-26%20110032.png)

将虚拟机Ubuntu的IP设置为固定地址，

![image-20201026110854439](wam_ros.assets/image-20201026110854439.png)

![image-20201026111218047](wam_ros.assets/image-20201026111218047.png)

在虚拟机Ubuntu终端中ping ROS主节点的IP，确保能ping通，

![image-20201026111253972](wam_ros.assets/image-20201026111253972.png)

确认虚拟机Ubuntu的IP地址是不是192.168.99.120，

![image-20201026111359743](wam_ros.assets/image-20201026111359743.png)

更改Ubuntu的~/.bashrc 中定义的环境变量，ROS主节点的IP和当前节点的IP，添加以下两行，

```shell
export ROS_MASTER_URI=http://192.168.99.100:11311
export ROS_IP=192.168.99.120
```

通过命令`echo $ROS_IP`来检查ROS_IP是否已经更改。

无线网络连接加上虚拟机的使用通常造成严重的延迟，因此最好使用有线网络。

## 工作流程

推荐的WAM开发流程可以是这样的，

```mermaid
graph TD
	id1["在已经搭建好WAM开发环境的笔记本虚拟机上写代码并编译通过"]-->
	id2["将代码上传至git服务器"]-->id3["确认要部署的PC的IP，并ssh登录"]-->
	id4["在目标PC上从git服务器pull代码并编译"]
```

检查部署PC的`~/.bashrc`文件，是否定义了ROS_MASTER_URI，ROS网络的主节点要启动并连接进网络。但有的时候，需要在连入ROS网络前先在本地测试，这时要先把主节点IP改为部署PC自己的IP，

```shell
export ROS_MASTER_URI=http://localhost:11311
```

在部署PC上启动ROS节点，

![image-20201020094943144](wam_ros.assets/image-20201020094943144.png)

## ROS编程

官方wiki和教程：[链接](http://wiki.ros.org/cn)

## ROS软件包

### ros_wam_ws



The WAM ROS package contains the portions of the barrett-ros-pkg required for both the WAM’s real-time control and interfacing PCs.

**wam_msgs** - Contains messages for the 'real-time' interface with the wam_node. The wam_node subscribes/publishes the messages within this directory.

**wam_srvs** - Contains WAM and BarrettHand specific services such as joint, cartesian, and pose position and velocity commands as well as other useful services.

**wam_teleop** - Contains a simple joy teleoperation for control of the WAM arm and BarrettHand.

**wam_node** - The libbarrett wrapper exposing various functionality of the WAM and BarrettHand to ROS.

### ros_usr_ws







### ros_ai_ws









## ROS例程：启动WAM节点

登录到WAM控制器（或SSH登录192.168.99.100），对软件包ros_wam_ws进行编译，

```bash
$ cd ~/estun_wam/code/ros_wam_ws
$ catkin_make -DNON_REALTIME=true
```

编译成功后，启动WAM的ROS节点，

```bash
$ roslaunch wam_node wam_node.launch
```

通常只需要输入前几个字母，然后按下tab键，命令会自动补齐。如果找不到，说明编译后的路径没有加入到环境变量中，需要执行

```bash
$ source devel/setup.bash 
```

节点顺利启动后，根据终端提示使能WAM。查看可用的服务和消息，

```bash
$ rostopic list
$ rosservice list
```


再打开第二个终端，调用ros service。给定WAM关节位置，注意命令行中单位为弧度，每个关节的运行范围如下表所示，

|      | 最小值（角度） | 最大值（角度） | 最小值（弧度） | 最大值（弧度） |
| ---- | -------------- | -------------- | -------------- | -------------- |
| J1   | -150           | 150            | -2.61          | 2.61           |
| J2   | -113           | 113            | -1.97          | 1.97           |
| J3   | -157           | 157            | -2.73          | 2.73           |
| J4   | -50            | 180            | -0.87          | 3.14           |
| J5   | -273           | 71             | -4.76          | 1.23           |
| J6   | -90            | 90             | -1.57          | 1.57           |
| J7   | -172           | 172            | -3.00          | 3.00           |

在另一个终端中，输入如下命令使WAM移动，
```bash
$ rosservice call /wam/joint_move "joints:
$ - 0.0
$ - 0.0
$ - 0.0
$ - 0.0
$ - 0.0
$ - 0.0
$ - 0.0"
```

给定WAM末端位姿，

```bash
$ rosservice call /wam/pose_move "pose:
$ position:
$  x: 0.048
$  y: 0.0
$  z: 0.618
$ orientation:
$  x: -0.0190
$  y: 0.9022
$  z: -0.2516
$  w: -0.3498"
```

使WAM回到Home位置，

```bash
$ rosservice call /wam/go_home
```

使WAM保持当前关节位置，

```bash
$ rosservice call /wam/hold_joint_pos "hold: true"
```

使WAM释放对当前关节位置的保持，

```bash
$ rosservice call /wam/hold_joint_pos "hold: false"
```

给定BarrettHand的手指位置，

```bash
$ rosservice call /bhand/finger_pos "radians:
$ - 0.0
$ - 0.0
$ - 0.0" 
```

## ROS例程：手柄控制

将罗技无线手柄的USB接口连接到控制器，在新的终端中编译软件包ros_usr_ws，并启动手柄的ROS节点，

```bash
$ roslaunch wam_teleop wam_joystick_teleop.launch
```

下图给出了手柄按键组合的定义，用户也可以自行修改代码改变按键定义，

![joystick_button_function](wam_ros.assets/joystick_button_function.png)

打开新的terminal，输入 `rostopic list` 加“tab”键列出有哪些可以订阅的话题，用户可进一步输入"/joy"来订阅手柄发布的话题，

```
rostopic echo /joy
```

按下手柄上的按钮，收到的消息将打印到屏幕上，

![image-20201014080930911](wam_ros.assets/image-20201014080930911.png)

手柄上有3个xy轴，每个轴2个维度，因此每个轴用一个含有6个元素的数组来表示。其中2个带摇杆的xy轴是有模拟量的，而1个只有按键的xy轴仅能输出数字量0或1来代表按钮是否按下。

## ROS例程：运动控制









## ROS例程：语音控制

