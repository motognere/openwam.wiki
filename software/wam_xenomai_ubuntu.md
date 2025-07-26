---
password:
---

## 基于Xenomai配置实时Ubuntu系统

如果使用Libbarrett v2.0.0，则不需要安装实时核，可直接在Ubuntu18.0中运行。如果需要实时性，则只能使用Libbarrett v1.2.4，目前可以支持Ubuntu16.04 (内核linux-4.9.38) + Xenomai 3.0.5。

安装Ubuntu16.04，安装时将用户名设置为wam，用户名信息记录在/etc/hosts里面。在后面的安装核配置过程中，经常会跳出无关的系统警告提示，可以通过修改文件`/etc/default/apport`中的`enabled`为0来取消这个警告提示。

下载并解压Linux内核，

```bash
wget https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.9.38.tar.gz
tar xf linux-4.9.38.tar.gz
```
下载并解压Xenomai，
```
wget https://xenomai.org/downloads/xenomai/stable/xenomai-3.0.5.tar.bz2
tar xf xenomai-3.0.5.tar.bz2
```

针对x86_64内核（64位），下载补丁，

```bash
wget https://xenomai.org/downloads/ipipe/v4.x/x86/ipipe-core-4.9.38-x86-4.patch
```
将补丁拷贝到linux-4.9.38文件夹中并进入文件夹，
```bash
cd linux-4.9.38
../xenomai-3.0.5/scripts/prepare-kernel.sh --arch=x86_64 --ipipe=ipipe-core-4.9.38-x86-4.patch
```

配置内核，

```bash
yes "" | make oldconfig
sudo apt install libncurses5-dev
make menuconfig
```

会出现如下配置Linux内核界面，

![image-20200721105657754](wam_xenomai_ubuntu.assets/image-20200721105657754.png)

按如下指导完成配置，

```
Recommended options:

* General setup
  --> Local version - append to kernel release: -xenomai-3.0.5
  --> Timers subsystem
      --> High Resolution Timer Support (Enable) 
* Xenomai/cobalt
  -->Core features 
    --> Shared interrupts (Enable)
  --> Sizes and static limits
    --> Number of registry slots (512 --> 4096)
    --> Size of system heap (Kb) (512 --> 4096)
    --> Size of private heap (Kb) (64 --> 256)
    --> Size of shared heap (Kb) (64 --> 256)
    --> Maximum number of POSIX timers per process (128 --> 512)
  --> Drivers
    --> CAN drivers 
        --> RT-Socket-CAN, CAN raw socket interface (Enable)
        --> Philips SJA1000 CAN controller (Enable)
            --> PEAK PCI Card (Enable)
* Power management and ACPI options
  --> CPU Frequency scaling
      --> CPU Frequency scaling (Disable)
  --> ACPI (Advanced Configuration and Power Interface) Support
      --> Processor (Disable)
  --> CPU Idle
      --> CPU idle PM support (Disable)
* Pocessor type and features
  --> Enable maximum number of SMP processors and NUMA nodes (Disable)
  // Ref : http://xenomai.org/pipermail/xenomai/2017-September/037718.html
  --> Processor family
      --> Core 2/newer Xeon (if "cat /proc/cpuinfo | grep family" returns 6, set as Generic otherwise)
  // Xenomai will issue a warning about CONFIG_MIGRATION, disable those in this order
  --> Transparent Hugepage Support (Disable)
  --> Allow for memory compaction (Disable)
  --> Contiguous Memory Allocation (Disable)
  --> Allow for memory compaction
    --> Page Migration (Disable)
* Device Drivers
  --> Staging drivers
      --> Unisys SPAR driver support
         --> Unisys visorbus driver (Disable)
```

安装编译实时核，

```bash
sudo apt install kernel-package
```

![image-20200721142524891](wam_xenomai_ubuntu.assets/image-20200721142524891.png)

```
CONCURRENCY_LEVEL=$(nproc) make-kpkg --rootcmd fakeroot --initrd kernel_image kernel_headers
```

编译之后会在上一层文件夹生成两个安装包，

linux-headers-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb

linux-image-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb

以上步骤需要联网，但有时目标硬件没有网卡，也可先在Linux 16.04虚拟机上执行以上步骤，再将最终生成的.deb文件拷贝到目标硬件中。

安装这两个包，

```bash
cd ..
sudo dpkg -i linux-headers-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb linux-image-4.9.38-xenomai-3.0.5_4.9.38-xenomai-3.0.5-10.00.Custom_amd64.deb
```

之后需要配置GRUB，可使用grub-customizer，

```bash
sudo update-grub
#Install Grub Customizer to graphically make our new kernel the default
sudo add-apt-repository -y ppa:danielrichter2007/grub-customizer
sudo apt-get update
sudo apt-get install -y grub-customizer
#Open the Grub 2 GUI 
sudo grub-customizer
```

打开GRUB GUI，并将Ubuntu, with Linux 4.9.38-xenomai-3.0.5上移到列表顶端，然后保存，重启。

重启之后首先确定现在跑的是不是cobalt内核，

```bash
uname -a
#Linux zili-vm 4.9.38-xenomai-3.0.5 #1 SMP Tue Jul 21 14:32:15 CST 2020 x86_64 x86_64 x86_64 GNU/Linux
dmesg | grep Xenomai
#[    0.569374] [Xenomai] scheduling class idle registered.
#[    0.569375] [Xenomai] scheduling class rt registered.
#[    0.569437] I-pipe: head domain Xenomai registered.
#[    0.570674] [Xenomai] Cobalt v3.0.5 (Sisyphus's Boulder) 
```

安装Xenomai，进入解压之后的文件夹xenomai-3.0.5，

```bash
cd xenomai-3.0.5
./configure --with-pic --with-core=cobalt --enable-smp --disable-tls --enable-dlopen-libs --disable-clock-monotonic-raw
make -j`nproc`
sudo make install
```

修改bashrc文件，增加Xenomai相关环境变量，

```bash
echo '
### Xenomai
export XENOMAI_ROOT_DIR=/usr/xenomai
export XENOMAI_PATH=/usr/xenomai
export PATH=$PATH:$XENOMAI_PATH/bin:$XENOMAI_PATH/sbin
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:$XENOMAI_PATH/lib/pkgconfig
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$XENOMAI_PATH/lib
export OROCOS_TARGET=xenomai
' >> ~/.xenomai_rc

echo 'source ~/.xenomai_rc' >> ~/.bashrc
source ~/.bashrc
```

测试Xenomai是否已经安装正确，下面这个程序用来测试Xenomai的延迟，

```bash
sudo xeno latency
```

或进入`/usr/xenomai/bin`路径，运行，

```bash
sudo ./latency
```

测试结果如下，

```
== Sampling period: 100 us
== Test mode: periodic user-mode task
== All results in microseconds
warming up...
RTT|  00:00:10  (periodic user-mode task, 100 us period, priority 99)
RTH|----lat min|----lat avg|----lat max|-overrun|---msw|---lat best|--lat worst
RTD|      3.534|    423.797|    836.280|   37251|     0|      3.534|    836.280
RTD|      3.359|    410.480|    753.889|   73158|     0|      3.359|    836.280
^C---|-----------|-----------|-----------|--------|------|-------------------------
RTS|      3.359|    417.138|    836.280|   73158|     0|    00:00:17/00:00:17
```

参考链接：

[1] [Xenomai 3.0.5 on Ubuntu 14.04/16.04](https://rtt-lwr.readthedocs.io/en/latest/rtpc/xenomai3.html), ([pdf](./wam_xenomai_ubuntu.assets/Xenomai 3.0.5 on Ubuntu 16.04.pdf))

[2] https://blog.csdn.net/wangyachao0803/article/details/81380889

[3] http://support.barrett.com/wiki/BuildingAPC/14-04-1_64_Install, ([pdf](./wam_xenomai_ubuntu.assets/Install Barrett System under Ubuntu 14.04.1 LTS with Xenomai 2.6.4.pdf))