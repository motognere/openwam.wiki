### ex08_teach_and_play --- WAM示教

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex08_teach_and_play
./ex08_teach_and_play
```

### 2. 相关函数说明

ex08实现的是对WAM示教的例程。结合代码，示教过程的实现如下所示。

```mermaid
graph TD
id1(L41-45,建立临时文件)--> id2(L50,开启重力补偿)
id2-->id3(L52-58,建立对象time,jpLogTg,jpLogger)
id3-->id4(L61-74,开始示教,连接各子系统的输入输出)
id4-->id5(L76-79,停止示教,停止记录数据)
id5-->id6(L83-87,从临时文件取值,保存在vector变量vec中)
id6-->id7(L88,对vec做插值)
id7-->id8(L90-L113,重复之前的轨迹)
id8-->id9(L16-117,删除临时文件,进入idle状态)
```

这里用到的比较重要的几个类和对象：

建立systems::Ramp对象time

建立systems:TupleGrouper<double,jp_tupe>对象jpLogTg,用于记录关节位置

建立systems::PeriodicDataLogger<jp_sample_type>对象jpLogger,用于周期性记录关节位置



连接关系：

<img src="wam_ex08_teach_and_play.assets/image-20200713162408230.png" alt="image-20200713162408230" style="zoom: 67%;" />

Ramp类继承自System类和SingleOutput类，

类声明：/inlcude/barrett/systems/ramp.h

类定义:

- inline函数：/include/barrett/systems/detail/ramp-inl.h

- 非inline函数：/src/systems/ramp.cpp

SingleOutput的构造函数会将outputValue的地址用来初始化output，

```mermaid
classDiagram
	SingleOutput <|-- Ramp
	System <|-- Ramp
	class SingleOutput{
		+ System::Output<OutputType> output
		+ System::Output<OutputType>::Value* outputValue	
	}
	class Ramp{
		# operate()	
	}
```







