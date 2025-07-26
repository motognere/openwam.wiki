## ex11_master_master --- 遥操作

### 1. 在Ubuntu中运行

本例程实现了WAM远程遥控另一台WAM的演示操作。运行指令的格式为`` ./ex11_master_master <remoteHost1> <remoteHost2>`` ，其中`` <remoteHost1>`` 为远程机械臂的IP地址，``<remoteHost2>``  为机械臂末端搭载的机械手IP地址。

```bash
#如何运行，假设两台机械臂的IP分别为192.168.0.10，192.168.0.20
#首先需要在两台机械臂的工控机上分别编译ex11并生成可执行文件
cd ~/libbarrett_examples
cmake .
make ex11_master_master
./ex11_master_master 192.168.0.10  ##./ex11_master_master 192.168.0.20
```

后续按照界面端打印的内容依次操作既可

本例程主要通过socket收发机械臂的关节角进行相互间的控制，即2台WAM机械臂之间可以相互控制，通过接受彼此的关节角，实现关节控制。

### 2. 相关函数说明

#### 2.1 函数入参检验: ``validate_args`` 

正常运行的指令格式为`` ./ex11_master_master <remoteHost1> <remoteHost2>`` ，其中`` <remoteHost1>`` 为远程机械臂的IP地址，``<remoteHost2>``  为机械臂末端搭载的机械手IP地址，所以函数的参数只能为2或3，若参数数量不对则会退出。

```c++
bool validate_args(int argc, char** argv) 
{
   if (argc != 2  &&  argc != 3) 
   {
      printf("Usage: %s <remoteHost> [--auto]\n", argv[0]);
      printf("  --auto : Automatically link WAMs and start Hand or Gimbals Hand Controller thread\n");
      return false;
   }
   return true;
}
```



#### 2.2 主函数: ``wam_main`` 

##### 2.2.1 参数初始化

```c++
const jp_type SYNC_POS(0.0); 
```
此处定义机械臂的初始关节位置，默认为(0,0,0,0,0,0,0)，该位置将作为远程遥控的预备位置，在开始实现远程操控前，机械臂会运动至该位置。



```c++
MasterMaster<DOF> mm(pm.getExecutionManager(), argv[1]);
```
申明MasterMaster类，并进行初始化，对socket网络连接进行初始化，此处定义了socket的连接的方式(若想了解socket可以参考另外一个[文档](../../ref/tutorials/socket/socket program.md))，创建了socket的服务端和客户端，分别用于发送本体机械臂信息和接受目标IP地址及端口的消息。

```c++
explicit MasterMaster(barrett::systems::ExecutionManager* em, char* remoteHost, int port = 5555, const std::string& sysName = "MasterMaster") :
   barrett::systems::SingleIO<jp_type,jp_type>(sysName), sock(-1), linked(false), numMissed(NUM_MISSED_LIMIT), theirJp(0.0)
   {
       sock = socket(PF_INET, SOCK_DGRAM, 0);//创建socket套接字
       flags = fcntl(sock, F_GETFL, 0);
       flags |= O_NONBLOCK;
	   err = fcntl(sock, F_SETFL, flags);//将socket设置为非阻塞
       buflenlen = sizeof(buflen);
	   err = getsockopt(sock, SOL_SOCKET, SO_SNDBUF, (char *)&buflen, &buflenlen);
       buflenlen = sizeof(buflen);
	   buflen = 5 * SIZE_OF_MSG;
       //若在发送数据时，希望不经历由系统缓冲区到socket缓冲区的拷贝而影响程序的性能，则进行下面的设置
	   err = setsockopt(sock, SOL_SOCKET, SO_SNDBUF, (char *)&buflen, buflenlen);
       buflenlen = sizeof(buflen);
	   err = getsockopt(sock, SOL_SOCKET, SO_SNDBUF, (char *)&buflen, &buflenlen);
       bind_addr.sin_family = AF_INET;
	   bind_addr.sin_port = htons(port);
	   bind_addr.sin_addr.s_addr = htonl(INADDR_ANY);
	   err = bind(sock, (struct sockaddr *)&bind_addr, sizeof(bind_addr));//将套接字与特定的IP地址和端口绑定起来
       
       their_addr.sin_family = AF_INET;
	   their_addr.sin_port = htons(port);
	   err = ! inet_pton(AF_INET, remoteHost, &their_addr.sin_addr);//将点分十进制的ip地址转化为用于网络传输的数值格式
       err = connect(sock, (struct sockaddr *)&their_addr, sizeof(struct sockaddr));//请求连接远程服务器
   }
em->startManaging(*this);//启动执行器
```




```c++
systems::connect(wam.jpOutput, mm.input);
```

此处申明一个systems类，每个systems类从它的 Inputs 接收到的数据，经过一个实现函数operate()，最后产生一个output。本例程中的connect绑定函数，将wam(外部机械臂)的Joint Position作为输出，mm(本体机械臂)的input作为输出，其数据类型如下。

```c++
public barrett::systems::SingleIO<typename barrett::units::JointPositions<DOF>::type, typename barrett::units::JointPositions<DOF>::type> 
```



除此之外，systems类还封装了许多其他的内置函数，systems::Callback 用于在系统中快速封装函数并使用到其他系统；systems::FirstOrderFilter 里面设计了一阶滤波器用于数据滤波，可以跳过调节滤波系数来控制滤波的稳定性和灵敏性； systems::PIDController 用于制作简单的反馈控制系统； systems::Summer 用于添加两个或多个数据流； systems::Wam 用于与 WAM 实时/异步交互。

本例程也是通过operate()函数实现系统的实现函数如下：

```c++
virtual void operate()
{
    {
        barrett::thread::DisableSecondaryModeWarning dsmw;
        send(sock, this->input.getValue().data(), SIZE_OF_MSG, 0);//将input中本体的JointPostion数据通过socket发送
		if (numMissed < NUM_MISSED_LIMIT) 
        {  // prevent numMissed from wrapping
            ++numMissed;
		}
		while (recv(sock, theirJp.data(), SIZE_OF_MSG, 0) == SIZE_OF_MSG) //接受目标IP地址及端口的消息，即接受远程机械臂的JointPosition
        {
            numMissed = 0;
		}
	}
	if ( !linked  ||  numMissed >= NUM_MISSED_LIMIT) 
    {
		linked = false;
		theirJp = this->input.getValue();
	}
	this->outputValue->setData(&theirJp);//将接受到的数据保存到master——master的成员Output中，用于后面的轨迹跟踪
}
```

开启重力补偿,將/etc/barrett/calibration_data/目录下的重力校准的数据输入,若末端的质量发生更改，则需要利用bt-wam-gravitycal来更新配置信息

```
wam.gravityCompensate();
```



### 2.3 根据用户输入实现不同的目的

要求用户进行输入，根据用户的输入进行不同的操作。

```c++
std::getline(std::cin, line);
switch (line[0]) 
{
    case 'l':
        ...;//连接远程机械臂，并进行关节角跟踪控制
        break;
    case 'g':
        ...;//初始化一个线程用于GimbalsHand的控制器
        break;
    case 'h':
        ...;//初始化一个线程用于Hand的控制
        break;
    case 't':
        ...;//查看和设置关节的PID参数
        break;
}
```



#### 2.3.1 远程连接机械臂

在2.2.1初始化后两台机械臂的socket就已经开始连接了，此处需要检查连接的标志位``linked``是否就绪并判断丢包是否超过了限制数目

```c++
if (mm.isLinked()) 
{
    mm.unlink();
} 
else {
    wam.moveTo(SYNC_POS);//移动到初始预备位置
    printf("Press [Enter] to link with the other WAM.");
    waitForEnter();
    mm.tryLink();
    wam.trackReferenceSignal(mm.output);//将另外一台机械臂mm的output并进行轨迹跟踪
    btsleep(0.1);  // wait an execution cycle or two
    if (mm.isLinked()) 
    {
        printf("Linked with remote WAM.\n");
    } else {
        printf("WARNING: Linking was unsuccessful.\n");
    }
}
```



#### 2.3.2 根据传感器来初始化

当输入的参数为3个时，会通过``foundGimbalsHandController()`` ,`` foundHand()``开始检测是否存在Gimbals Hand Controller、Hand，然后初始化相应的传感器驱动，通过boost库创建线程和绑定执行函数。

**(1) GimbalsHandController 万向节手控制器** 



```c++
boost::thread* ghcThread = NULL;
if (ghcThread == NULL) 
{
    if (pm.foundGimbalsHandController()) 
    {
        //初始化线程
        ghcThread = new boost::thread(ghcEntryPoint, pm.getGimbalsHandController(), argv[1]);//线程绑定函数ghcEntryPoint，并传入GimbalsHandController参数
        printf("Started Gimbals Hand Controller thread.\n");
    } 
    else 
    {
        printf("WARNING: No Gimbals Hand Controller found.\n");
	}
} 
else 
{
    ghcThread->interrupt();
    ghcThread->join();
    delete ghcThread;
    ghcThread = NULL;
    printf("Stopped Gimbals Hand Controller thread.\n");
}
```

ghcEntryPoint函数建立socket连接并获取传感器的信息，将这些信息进行封装和发送。

```c++
void ghcEntryPoint(GimbalsHandController* ghc, const char* remoteHost) 
{
    static const int SIZE_OF_MSG = sizeof(unsigned char);
    int sock = openSocket(remoteHost);//建立socket连接
    unsigned char data = 0, data_1 = 0;
    while ( !boost::this_thread::interruption_requested() )//得到当前线程是否有一个interrupt请求。若有interrupt请求，线程在运行至interruption_point时会结束。 
    {
        ghc->update();//获取指针、拇指、摇杆、中指的最新状态
        data =	(ghc->getPointerOpen() << 0) | (ghc->getPointerClose() << 1) |
                  (ghc->getMiddleOpen() << 2) | (ghc->getMiddleClose() << 3) |
                  (ghc->getThumbOpen() << 4) | (ghc->getThumbClose() << 5) |
                  (ghc->getRockerUp() << 6) | (ghc->getRockerDown() << 7);//将传感器的状态按位保存
        send(sock, &data, SIZE_OF_MSG, 0);//socket发送数据
        if (data != data_1) {
            printf("%d,%d  %d,%d  %d,%d  %d,%d  %f\n",
                   ghc->getThumbOpen(), ghc->getThumbClose(),
                   ghc->getPointerOpen(), ghc->getPointerClose(),
                   ghc->getMiddleOpen(), ghc->getMiddleClose(),
                   ghc->getRockerUp(), ghc->getRockerDown(),
                   ghc->getKnob());
            data_1 = data;
        }
        btsleep(0.01);
    }
    close(sock);
}
```



**(2) hand 手臂传感器**



```c++
boost::thread* handThread = NULL;
if (handThread == NULL) 
{
	if (pm.foundHand()) 
	{
		Hand* hand = pm.getHand();//新建一个Hand的句柄用于手的操作
		printf("Press [Enter] to initialize Hand. (Make sure it has room!)");
        waitForEnter();
        hand->initialize();//Hand类的初始化
        handThread = new boost::thread(handEntryPoint, hand, argv[1]);//线程绑定函数handEntryPoint
        printf("Started Hand thread.\n");
    } 
    else {
        printf("WARNING: No Hand found.\n");
    }
} 
else {
    handThread->interrupt();//线程中断执行
    handThread->join();
	delete handThread;
	handThread = NULL;
	printf("Stopped Hand thread.\n");
}
```

手抓传感器会通过接受socket发来的指令进行控制

```c++
void handEntryPoint(Hand* hand, const char* remoteHost) 
{
    static const int SIZE_OF_MSG = sizeof(unsigned char);
    int sock = openSocket(remoteHost);//建立socket连接
    unsigned char data = 0, data_1 = 0;
    Hand::jv_type hjv;
    const int MAX_MISSED = 50;
    int numMissed = MAX_MISSED;
    while (!boost::this_thread::interruption_requested()) //得到当前线程是否有一个interrupt请求。若有interrupt请求，线程在运行至interruption_point时会结束。
    {
        // Get any packets in the buffer
        if (numMissed <= MAX_MISSED) 
        {  // Keep numMissed from wrapping.
            ++numMissed;
        }
        while (recv(sock, &data, SIZE_OF_MSG, 0) == SIZE_OF_MSG) //接受socket消息
        {
            numMissed = 0;
        }
        // If things havn't changed, just wait and loop
        if (numMissed  ||  data == data_1) {
            // If we havn't seen a message in a while, stop the Hand.
            if (numMissed == MAX_MISSED) {
                printf("Sending stop command to hand.\n");
                hand->idle();
            }
        } else {
            hjv[0] = velCommand(data & (1<<2), data & (1<<3));  // Middle
            hjv[1] = velCommand(data & (1<<0), data & (1<<1));  // Pointer
            hjv[2] = velCommand(data & (1<<4), data & (1<<5));  // Thumb
            hjv[3] = velCommand(data & (1<<6), data & (1<<7));  // Rocker
            hand->velocityMove(hjv);
            std::cout << "Velocity: " << hjv << std::endl;

            data_1 = data;
        }
        btsleep(0.01);
    }
    close(sock);
}
```



#### 2.3.3 查看和设置关节的PID参数

首先需要用户输入想要改变PID参数的关节名称，系统会对该参数进行检查，以避免超限

```c++
size_t jointIndex;
{
    size_t jointNumber;
    std::cout << "\tJoint: ";
    std::cin >> jointNumber;
    jointIndex = jointNumber - 1;
    if (jointIndex >= DOF) {
        std::cout << "\tBad joint number: " << jointNumber;
        break;
    }
}
```

用户选择需要设置PID的哪个参数，p代表Kp，i代表Ki，d代表Kd，并且会读取当前该关节的参数值以供参考

```c++

char gainId;
std::cout << "\tGain identifier (p, i, or d): ";
std::cin >> line;
gainId = line[0];
std::cout << "\tCurrent value: ";
switch (gainId) {
    case 'p':
        gainTmp = wam.jpController.getKp();
        break;
    case 'i':
        gainTmp = wam.jpController.getKi();
        break;
    case 'd':
        gainTmp = wam.jpController.getKd();
        break;
    default:
        std::cout << "\tBad gain identifier.";
}
std::cout << gainTmp[jointIndex] << std::endl;
```

在选择完设置哪一项参数后，用户需要输入该参数的具体大小

```c++
std::cout << "\tNew value: ";
std::cin >> gainTmp[jointIndex];
switch (gainId) {
    case 'p':
        wam.jpController.setKp(gainTmp);
        break;
    case 'i':
        wam.jpController.setKi(gainTmp);
        break;
    case 'd':
        wam.jpController.setKd(gainTmp);
        break;
    default:
        std::cout << "\tBad gain identifier.";
}
```



下面的视频展示了WAM在双主模式下遥操作的例程：[视频链接](http://192.168.10.151/Li/open-wam/-/blob/master/video_demo/teleop.mp4)

