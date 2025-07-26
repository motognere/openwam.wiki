Wam类说明



WAM类的作用是将输入的关节转矩指令`jt_type`转换为输出的关节转速`jv_type`或者关节角度指令`jp_type`。

```mermaid
graph LR
	in(jt_type)-->wam-->out1(jv_type)
	wam-->out2(jp_type)
```

Wam类的构成如下，





##### 成员函数


###### moveTo()

根据第一个输入参数的类型，moveTo()有4个重载函数：关节位置类型jp_type，工具笛卡尔位置类型cp_type，工具姿态类型Eigen::Quaterniond（四元数），和工具位姿类型pose_type。

moveTo()建立新线程moveToThread()，wam-inl.h L341。

```mermaid
graph TD
	id1("moveToThread()")-->id2(Spline spline)
	id2-->id3("TrapezoidalVelocityProfile profile()")
	id3-->id4("Ramp time()")
	id4-->id5("trajectory()")  
```

###### trackReferenceSignal()

这个函数的调用关系如下，

```mermaid
graph TD
	id1("trackReferenceSignal(System::Output<T>& referenceSignal)")-->id2("supervisoryController.connectInputTo(referenceSignal)")
	id2-->id3("Converter<OutputType>::connectInputToNoThrow(System::Output<T>& output)")
	id3-->id4("Converter<OutputType>::getInput()")
```

变量std::list<Conversion<OutputType>*> conversions记录了所有controller的输入输出类型的对应关系，这种记录是在wam的析构函数(wam-inl.h)中通过调用supervisoryController.registerConversion()实现的。如下所示，makeIOConversion()返回IOConversion类的对象，registerConversion()将这些对象压入链表conversions中。

```mermaid
graph TD
	id1(WAM constructor)-->id2("supervisoryController.registerConversion()")
	id2-->id3("makeIOConversion()")
```

回到上一个流程图，函数Converter<OutputType>::getInput()找出conversions里面哪一个输入输出类型对应关系里的输入类型和referenceSignal的类型一样。这个对应关系是Conversion类型，保存在conversion变量中。

supervisorController是一个System派生类，它根据输入类型判断并控制输入应该连接到哪个controller，然后将controller的输出连接到supervisorController这个系统的输出上。

![image-20200803142222388](wam_wam_class.assets/image-20200803142222388.png)











