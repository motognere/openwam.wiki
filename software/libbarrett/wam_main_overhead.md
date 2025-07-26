# 运行在wam_main()之前的代码

如果点开每一个例程，会发现顶层的机器人控制都是包含在wam_main()中的，用户自己开发的算法也应该放在wam_main()中。但实际上，在运行这个函数之前，在*./inlcude/barrett/standard_main_function.h*定义的main()中其实已经运行了一些其他代码。

```flow
st=>start: main()
op0=>operation: 1) 定义ProductManager对象pm
op1=>operation: 2) pm.waitForWam()
op2=>operation: 3) pm.wakeAllPucks()
cond=>condition: 4) pm.foundWamX()
op4=>operation:  5) pm.getWamX()
op5=>operation: 6) wam_main()
end=>end: return

st->op0->op1->op2->cond
cond(yes)->op4->op5->end
cond(no)->end

```
1)ProductManager对象pm的初始化请参看 [ProductManager对象pm](#ProductManager对象pm)一节。

2)pm.waitForWam()这个函数主要是针对WAM安全板的。
它首先调用foundSafetyModule()（此函数调用getPuck(SAFETY_MODULE_ID)获得Puck类型的指针）. getPuck()遍历Puck指针类型的vector pucks,将获得ID与SAFETY_MODULE_ID比较来判断是否存在安全板（即safety module）。如果不存在，返回Null,如果存在返回Puck类指针。如果不存在安全板，则foundSafetyModule()返回1，退出并打印错误。
之后，调用getSafetyModule()，如果还没有建立SafetyModule对象，则根据getPuck()返回的Puck指针建立一个sm（参看[SafetyModule对象sm](#SafetyModule对象sm)一节）。所一个这里隐含的调用了SafetyModule的constructor，而constructor会调用setPuck()来更新Puck的类型（safety_module.cpp L54）。Puck有4种类型：PT_Monitor, PT_Safety（安全板）, PT_Motor（电机驱动器）, PT_ForceTorque（F/T传感器）, PT_Unknown（puck.h L59）。另外，constructor还会调用setDefaultSafetyLimits()来重置Puck的转矩、转速限值。

3)pm.wakeAllPucks()调用getPucks()获得Puck类型的vector pucks，然后调用Puck::wake()。Puck::wake()遍历pucks，通过设置Puck的STAT属性为STATUS_READY切换其状态（puck.cpp L160）。对属性的设置和读取利用了Puck::setProperty()和Puck::getProperty()，其与CAN通讯底层函数bus.send()相关，请参阅[WAM通讯](./wam_network.md)章节。

4)pm.foundWamX()检查总线上是否有X个Puck，如果没有，则返回0。
foundWamX()是如何判断Puck是否存在呢？这个要看pm的constructor，其调用enumerate()函数将Puck指针保存在vector wamPucks中。foundWamX()遍历wamPucks来判断Puck的存在。

5)之后pm.getWamX()也先调用foundWamX()判断。Wam指针是由pm.getWamX()获得的，根据DOF的值有3种类型：Wam<3>， Wam<4> 和 Wam<7>，它根据RealTimeExecutionManager指针、Puck指针vector、SafetyModule指针和Config指针建立Wam对象wamX（请参看[Wam对象wamX](#wamX)一节）。这一过程比较复杂，不仅隐含的调用了Wam的constructor，也隐含的调用了RealTimeExecutionManager和SafetyModule的constructor（请参看[RealTimeExecutionManager对象rtem](#rtem)一节）。
并在Wam的constructor中通过connect()将WAM控制框图中的“小系统”端口连接起来。最后，pm.getWamX()调用startExecutionManager()启动每2ms的控制环实时运算。pm.getWamX()的调用过程如下，注意这里不是pm.getWamX()的流程图。

```flow
st=>start: getwamX()
standard_main_function.h L111

op1=>operation: wamX = new systems:Wam<X>()
product_manager.cpp L414

op2=>operation: Wam constructor
connect(llww.jpOutput, kinematicsBase.jpInput)
kinematicsBase.jpInput.out 指向 llww.jpOutput
llww.jpOutput.inputs 挂载 kinematicsBase.jpInput 到链表
wam-inl.h L101

op3=>operation: input.pushExecutionManager()
input ~ kinematicsBase.jpInput
helpers.h L58

op4=>operation: output->parentSys->setExecutionManager(parentSys->em);\
sys-inl.h L70\
output->parentSys ~ llww
parentSys ~ kinematicsBase

st->op1->op2->op3->op4

```

#### Wam对象wamX

Wam类的constructor在wam.h L127中定义，在wam-inl.h L65中被重载。constructor需要的输入包括：ExecutionManager指针, Puck指针vector，SafetyModule指针，和Settings。

Wam类constructor初始化llww，kinematicsBase，gravity等一系列“小系统”模块（请参看控制系统框图WAM Training Documentation.pdf P22），并通过connect()函数将它们的输出输入端口连接起来。

input and output are objects of system port class Input and Output.
connect() links input.output pointing to output, furthermore, fills boost intrusive list output.inputs with input so that to which input ports each output port connects is known. At last it calls input.pushExecutionManager(). 

input.pushExecutionManager():
if input.output is connected to an output object, it calls the output parent system setExecutionManager(parentSys->em), which is defined in system.cpp L94.

makeIOConversion() creates IOConversion object and return its pointer. The IOConversion class inheriting from Conversion class is defined in io_conversion.h.
supervisoryController is a member of Wam declared as Converter class. The supervisoryController.registerConversion() defined in Converter class in converter-inl.h takes Conversion object pointer as variable and place it at the front of the list of conversions.



#### ProductManager对象pm

ProductManager类包含：

- enumerate()函数：搜索总线上的Puck节点，更新vector容器pucks。根据Puck的ID顺序更新vector容器wamPucks和handPucks。
- wakeAllPucks()函数：唤醒pucks中的Puck，设置其状态为STATUS_READY。
- foundSafetyModule()函数：通过Puck ID判断是否存在安全板。
- getSafetyModule()函数：获得安全板的指针。
- 类似的，判断WAM、FT Sensor、Hand等是否存在，获得相应的指针。
- 如果不存在RealTimeExecutionManager类的对象，通过RealTimeExecutionManager类建立一个，周期为2ms，优先级为50。
- startExecutionManager()启动RealTimeExecutionManager。

综上，ProductManager类包含了总线上所有存在的各种对象的指针（如Puck，Hand，FT Sensor，安全板，WAM等），以及RealTimeExecutionManager类的对象rtem，CommunicationsBus类的对象bus。

ProductManager类的初始化过程如下，


```flow
st=>start: ProductManager constructor
op1=>operation: load config file,
default.conf defines bus port
op2=>operation: bus->open L126,
defined in can_socket-linux.cpp
op3=>operation: enumerate()

st->op1->op2->op3

```

ProductManager::enumerate()在ProductManager类初始化的最后会被调用，搜索总线上的Puck节点，
```flow
st=>start: ProductManager::enumerate()
op1=>operation: Return index number,
propId = Puck::getPropertyId(),
>> getPropertyIdNoThrow(),
uses Property_list.cpp
op2=>operation: Iterate Puck ID (1~31),
Puck::tryGetProperty()
>> getPropertyHelper()
>> sendPropretyRequests()
    >>thread operation, bus.send()
>> receiveGetPropertyReply()
Return pucks id,
p = getPuck(id);
cond=>condition: Property return exists?
op3=>operation: deletePuck()
op4=>operation: Update p if exists,
Create p if doesn't exist, and
push into pucks vector,
pucks.push_back(p);
op5=>operation: Search and log found devices,
WAM(DOF),Safety Module,FT Sensor,BHand

st->op1->op2->cond
cond(no)->op3->op5
cond(yes)->op4->op5
```

#### SafetyModule对象sm




#### RealTimeExecutionManager对象rtem





### CAN驱动

Before running wam_main(), main() defined in standard_main_function.h is run firstly.

The main() -> pm.wakeAllPucks() -> Puck::wake() defined in puck.cpp

Puck::wake() -> setProperty() defined in puck-inl.h -> bus.send()
bus is of type bus::CommunicationBus defined in communication_bus.h, where pure virtualtion send() is declared.

CommunicaitonBus has two children class: CANSocket defined in can_socket.h, BusManager defined in bus_manager.h

CANSocket declares virtual int send(), which is implemented in two cpp files: can_socket-linux.cpp, can_socket-rtcan.cpp
If libbarrett is complied with $cmake .-DNON_REALTIME=true, it doesn't include realtime(Xenomai) support, it uses the non-realtime send() function in can_socket-linux.cpp. Else, it uses the realtime send() function in can_socket-rtcan.cpp.
Check src/CMakeLists.txt L48, if (NON_REALTIME)...


