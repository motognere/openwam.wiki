# Libbarrett库的安装

## 安装Libbarrett v1.2.4

Libbarrett v1.2.4的安装参考libbarrett-v1.2.4/README.txt。

安装Libbarrett前，请先安装以下依赖。

```bash
$ sudo apt-get update
$ sudo apt-get install python-dev python-argparse
$ sudo apt-get install libeigen2-dev libboost-all-dev libgsl0-dev
$ sudo apt-get install libxenomai-dev libxenomai1 
$ wget http://web.barrett.com/svn/libbarrett/dependencies/libconfig-1.4.5-PATCHED.tar.gz
$ tar -xf libconfig-1.4.5-PATCHED.tar.gz
$ cd libconfig-1.4.5
$ ./configure && make && sudo make install
$ cd ../
$ rm -rf libconfig-1.4.5 libconfig-1.4.5-PATCHED.tar.gz
```
如果提示错误`E: Unable to locate package libeigen2-dev`，则需要下载安装Eigen2的库，Eigen-v2.0.14的[下载地址](https://gitlab.com/libeigen/eigen/-/tree/2.0.14)。下载好eigen-2.0.14.tar.gz之后，运行如下命令安装Eigen2，
```bash
tar -xzvf eigen-2.0.14.tar.gz 
cd eigen-2.0.14/
mkdir build
cd build/
cmake ..
make
sudo make install
```

然后，下载并安装Libbarett，
```bash
$ cd ~/
$ git clone https://github.com/BarrettTechnology/libbarrett.git
$ cd libbarrett
$ cmake .
$ make
$ sudo make install
```
关于Libbarrett v1.2.4的详细安装步骤的原始描述可参阅[网址](https://git.barrett.com/software/libbarrett/blob/devel/README.md)或[文档](../doc/readme.txt_v1.2.4_software_libbarrett_gitlab.pdf)。

若想知道make install都做了些什么，可以查看libbarrett-v1.2.4/CMakeLists.txt，更简单的方法是运行`cmake-gui`，打开CMakeCache.txt查看CMake配置参数。

文件名 | 安装位置
------|--------
库头文件(Boost,Eigen2,Xenomai,Python,Curses) | /usr/include
库文件(Boost,Eigen2,Xenomai,Python,Curses)|/usr/lib
配置文件|/etc/barrett
Barrett库|/usr/local/lib
Barrett库头文件|/usr/local/include
标定程序（零位、重力、自紧）|/usr/local/bin
CMake-find模块barrett-config.cmake|/usr/local/share/barrett
标准标定文件|/etc/barrett
例子libbarrett_examples|~/libbarrett_examples
Sandbox代码|~/libbarrett_sandbox

安装好以后，需要编写自己的代码时，请将~/libbarrett_examples/CMakeLists.txt拷贝到另一个文件夹，并在这个文件夹中编写代码。

安装好Libbarret以后，在WAM PC上编译、运行例程如下，
```bash
cd ~/libbarrett_examples
cmake .
make ex02_hold_position
./ex02_hold_position

```
需要注意的是，虽然用户可以在非实时操作系统开发、编译Libbarrett程序，但只能在Barrett开发的实时操作系统中运行。所以，推荐的方式是将开发好的程序拷贝到WAM内部的PC上，再重新编译、运行。具体内容请查阅[网址](http://support.barrett.com/wiki/WAM/DetailedSystemOperation)或[文档](../doc/support_barrett_com_wiki_WAM_DetailedSystemOperation.pdf)。

## 安装Libbarrett v1.2.5

**对Libbarrett v1.2.5的修改**

在[wam_xenomai_ubuntu](./wam_xenomai_ubuntu.md)中介绍了将Linux内核升级到4.9.38，将xenomai升级到3.0.5。但是Libbarrett v1.2.5并不是基于这个版本的Linux内核和xenomai开发的，因此需要做一些修改。

具体修改的内容可通过代码对比软件查看libbarrett-dev-1.2.5和libbarrett-1.2.5-xenomai-3.0.5这两个文件夹，修改的文件包括：

- libbarrett-dev-1.2.5/cmake/modules/FindXenomai.cmake
- libbarrett-dev-1.2.5/examples/CMakeLists.txt
- libbarrett-dev-1.2.5/programs/CMakeLists.txt
- libbarrett-dev-1.2.5/src/bus/can_socket_rtcan.cpp
- libbarrett-dev-1.2.5/src/CMakeLists.txt
- libbarrett-dev-1.2.5/src/os.cpp
- libbarrett-dev-1.2.5/tests/CMakeLists.txt
- libbarrett-dev-1.2.5/CMakeLists.txt

**Libbarrett v1.2.5的安装**
参考libbarrett-1.2.5-xenomai-3.0.5/README.txt，安装Libbarrett前，请先安装以下依赖。

```bash
$ sudo apt-get update
$ sudo apt-get install git g++ cmake libncurses5-dev python-dev python-argparse
$ sudo apt-get install libeigen3-dev libboost-all-dev libgsl0-dev
# $ sudo apt-get install libxenomai-dev libxenomai1 # 这个是xenomai 2.0的工具，与3.0不兼容

$ wget http://web.barrett.com/support/WAM_Installer/libconfig-1.4.5-PATCHED.tar.gz
$ tar -xf libconfig-1.4.5-PATCHED.tar.gz
$ cd libconfig-1.4.5
$ ./configure && make && sudo make install
$ cd ../
$ rm -rf libconfig-1.4.5 libconfig-1.4.5-PATCHED.tar.gz
```

修改rc.local如下，

```bash
export VERSION=`uname -r`
if [ "$VERSION"="4.9.38-xenomai-3.0.5" ]; then
  /usr/xenomai/sbin/rtcanconfig rtcan0 -b 1000000 start
else
  ip link set can0 up type can restart-ms 100 bitrate 1000000
  ip link set can1 up type can restart-ms 100 bitrate 1000000
fi

/opt/ros/script.sh

exit 0
```

将解压的libbarrett-1.2.5-xenomai-3.0.5文件夹拷贝到Home路径下，然后安装Libbarett，

```bash
$ cd libbarrett-1.2.5-xenomai-3.0.5
$ mkdir build # 为cmake生成的文件建立文件夹
$ cd build
$ cmake ..
$ make
$ sudo make install
$ cd ../examples # 编译例程
$ mkdir build && cd build
$ cmake ..
$ make # 例程不需要install
```

在非实时核里用ifconfig可以看到can0和can1，通过grub-customizer修改内核并重启，会发现在实时核通过ifconfig是看不到can0和can1的，需要通过`cat /proc/rtcan/devices`来查看CAN设备的状态。

如以上步骤已经正确进行了，那么可以运行第一个例程检查是否已经正确安装，

```
$ cd libbarrett-1.2.5-xenomai-3.0.5/examples/build
$ sudo ./ex01_initialize_wam
```



## 安装Libbarrett v2.0.0

Libbarrett v2.0.0的安装参考libbarrett-2.0.0/libbarrett-devel/README.txt。

这个版本是在非实时内核编译的（标准Ubuntu18.04内核），只适用于对硬实时要求不高的应用场景。

下载安装包，

```
cd ~/
git clone https://git.barrett.com/software/libbarrett.git
cd libbarrett
```

安装依赖库，

```
cd scripts
./install-dependencies.sh
```

配置CAN总线通讯硬件并重启系统，

```
./setup-hardware.sh
sudo reboot
```

在非实时核编译Libbarrett，

```
cmake .
make
sudo make install
```

更新或安装配置文件，

```
make install_config
```

将库打包为tar-ball，

```
make package
```

安装完Libbarrett，配置文件安装在`/etc/barrett`，为了方便每个用户维护各自的配置文件，默认情况下配置文件先从`~/.barrett`读取。如果文件不存在，再从路径`/etc/barrett`读取。

生产Eclipse IDE的工程文件，

```
cmake . -G"Eclipse CDT4 - Unix Makefiles"
```

在Ecllipse中，使用File -> Import -> General -> Existing Projects into Workspace导入工程。详细的实现方法请参考http://www.paraview.org/Wiki/Eclipse_CDT4_Generator。