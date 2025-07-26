# WAM开发环境搭建

如果是采购我司提供的WAM控制器，用户无需自己搭建下述开发环境。

但有的时候，用户需要在部署代码到WAM之前能够在另一台PC上开发，或者需要组建自己的WAM控制器，可以参考下面搭建步骤。

## 安装 Ubuntu

用户可选择是否使用虚拟机[VMware](https://www.vmware.com/hk/products/workstation-player/workstation-player-evaluation.html)，并在虚拟机中安装Ubuntu。

根据Libbarrett版本，目前仅支持Ubuntu16.04或Ubuntu18.0。安装Ubuntu的步骤请参阅[链接](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview)。

## 安装 CMake

[CMake](https://cmake.org/)是一个用来控制软件编译过程的跨操作系统的工具，无需用户编写make文件，适用于大型的软件开发项目。

```bash
sudo apt-get install cmake
sudo apt-get install cmake-curses-gui
sudo apt install cmake-qt-gui
```
运行`cmake-gui`可打开CMake GUI。CMake生成的CMakeCache.txt包含了所有CMake的配置参数，此文件可以由CMake GUI打开。

## 安装 Xenomai 补丁

目前实时操作系统由Ubuntu+Xenomai实现，Ubuntu版本，Linux内核版本和Xenomai版本需要互相匹配。如对实时性要求较高，请与我司联系，提供实时操作系统的WAM控制器。


## 安装 Libbarrett

Libbarrett是一个开源的（GPL lincense），用C++实现的可实时控制WAM的库。除了WAM，它还兼容了其他几个产品的控制，如BarrettHand灵巧手，六维力传感器和微型伺服Puck。它提供了从底层到上层的控制API。Libbarrett目前有以下两个稳定版本，

| Libbarrett版本 | Ubuntu版本 | Linux内核版本 | 实时补丁（可选） |
| -------------- | ---------- | ------------- | ---------------- |
| v 2.0          | 18.0       | --            | 不支持实时       |
| v 1.2.4        | 16.04      | 4.9.38        | Xenomai 3.0.5    |

两个版本如果不打Xenomai补丁，则都运行于非实时控制模式，底层通讯调用Linux Socket CAN驱动。只有v1.2.4版本可以支持实时控制，打了Xenomai补丁后，底层通讯改为调用Xenomai RT Socket CAN驱动。使用Linux Socket CAN驱动，在cmake编译时添加`-DNON_REALTIME=true`选项到cmake命令。

Libbarrett的详细安装过程可参考这个[文档](http://git.estun.com:8085/Li/open-wam/-/blob/master/source_code/libbarrett/README.txt)，整理如下。使WAM控制器连接互联网，通过SSH远程登录到WAM控制器。首先，安装以下依赖（Python, Eigen, Boost, Xenomai, Libconfig），

```bash
$ sudo apt-get install python-dev python-argparse
$ sudo apt-get install libeigen2-dev libboost-all-dev libgsl0-dev
$ sudo apt-get install libxenomai-dev libxenomai1
$ wget http://git.estun.com:8085/Li/open-wam/-/raw/master/source_code/dependencies/libconfig-1.4.5-PATCHED.tar.gz
$ tar -xf libconfig-1.4.5-PATCHED.tar.gz
$ cd libconfig-1.4.5
$ ./configure && make && sudo make install
$ cd ../
$ rm -rf libconfig-1.4.5 libconfig-1.4.5-PATCHED.tar.gz
```

然后，下载并安装Libbarrett，

```bash
$ cd ~/
$ wget http://git.estun.com:8085/Li/open-wam/-/raw/master/source_code/libbarrett/libbarrett-v1.2.4-fe17867bb119b4c21121a241173e8e277406cfcc.tar.gz
$ sudo apt install libncurses5-dev
$ tar -xf libbarrett-v1.2.4-fe17867bb119b4c21121a241173e8e277406cfcc.tar.gz
$ cd libbarrett-v1.2.4-fe17867bb119b4c21121a241173e8e277406cfcc
$ cmake .
$ vim ./programs/autotension.cpp # 修改L553为：bool AutoTension<DOF>::engage(int motor, double timeout) {
# 修改L215为：bool engage(int motor, double timeout = 20.0);
$ make
$ sudo make install
$ cd ../

```

在编译Libbarrett的时候，如果出现“std=C++11”相关的错误提示，请在CmakeLists.txt添加如下命令来声明使用 C++ 11标准进行编译，

```cmake
set(CMAKE_CXX_STANDARD 11)
```

在编译Libbarrett的时候，如果实现线程相关的错误提示（说明没有安装Xenomai补丁，没有RTSocketCAN驱动），请在cmake命令中添加选项声明是否使用实时特性，

```bash
$ cmake . -DNON_REALTIME=true
```

`make install`命令会把文件拷贝到如下路径: 

- 头文件拷贝到**/usr/local/include/**；

- 配置文件和标定数据拷贝到**/etc/barrett**；
- Libbarrett例程和sandbox文件夹拷贝到**~/libbarrett_examples**和**~/libbarrett_sandbox**；
- 动态链接库（.so文件）拷贝到**/usr/local/lib**；
- btclient可执行文件（如bt-wam-zerocal，bt-wam-gravitycal和bt-wam-autotension）拷贝到/**usr/local/bin**，允许用户从任何路径下来运行零位补偿和重力补偿程序；
- Libbarrett CMake-find模块（barrett-config.cmake）拷贝到**/usr/local/share/barrett**，方便用户使用和链接Libbarrett。

安装完毕以后，WAM的配置文件安装在路径：/etc/barrett，但有的时候存在多用户使用同一台WAM的情况，可以将用户的WAM配置文件保存在路径：~/.barrett。程序会优先从 ”~/.barrett“ 读取配置文件，如果不存在，则再去默认位置 ”/etc/barrett“ 读取。

其他的Makefile命令还有：

- `make install_config`，仅更新和安装配置文件；
- `make package`，将库打包成tar-ball文件。

## 安装 ROS

ROS可以使用户更方便的使用WAM，而不需要对Libbarrett提供的API非常熟悉。WAM的ROS包将Libbarrett重新打包成了符合ROS标准的接口。目前，我们有两个基于Ubuntu的ROS版本：

| Ubuntu Version | Libbarrett Version | ROS Version    |
| -------------- | ------------------ | -------------- |
| 14.04/16.04    | v 1.2.4            | Indigo/Kinetic |
| 18.04          | v 2.0.0            | Melodic        |

ROS的安装步骤请参考[链接](http://wiki.ros.org/ROS/Installation)，安装好以后建立Catkin Workspace，

```bash
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/
$ catkin_make
```

从Git下载WAM的ROS包，

```bash
$ cd ~/catkin_ws/src
$ git clone https://git.barrett.com/software/barrett-ros-pkg.git
$ cd .. 
$ catkin_make -DNON_REALTIME=true
```
编译附加选项应根据实际情况添加，如果Ubuntu系统运行的是非实时内核，Libbarrett也是非实时版本编译的，那么这里应该加上`-DNON_REALTIME=true`，否则编译会出错。

如果网络中有多个ROS节点在运行，那么需要设置环境变量`ROS_MASTER_URI`和`ROS_IP`。

```bash
$ echo ‘export ROS_MASTER_URI=http://<ip address of master node>:11311’  >>  ~/.bashrc
$ echo ‘export ROS_IP=http://<ip address of local node’ >> ~/.bashrc
$ source ~/.bashrc
```
登录到WAM控制器（或SSH登录192.168.99.100），启动WAM的ROS节点，检查是否正常，

```bash
$ roslaunch wam_node wam_node.launch
```

