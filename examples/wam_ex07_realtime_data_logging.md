## ex07_realtime_data_logging
## ex07_realtime_data_logging --- WAM日志实时打印

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex07_realtime_data_logging
./ex07_realtime_data_logging /home/robot/log.txt
```

本例程展示了如何使用日志打印功能。

### 2. 相关函数说明

本里程定义了3个system: 

- systems::Ramp time: 用于输出时间戳
- systems::TupleGrouper<double, jp_type, jv_type, jt_type, cp_type, Eigen::Quaterniond> tg: 模板类，用于整合数据
- systems::PeriodicDataLogger<tuple_type> logger： 用于日志打印

![image-logSystem](wam_ex07_realtime_data_logging.assets/image-logSystem.png)

主函数的定义及相关注释如下：
&emsp; &emsp;  本例程展示了如何使用日志打印(包括系统时间、关节角、速度、力矩、笛卡尔空间位置、姿态)功能，日志文件首先会存放于临时文件``/tmp/btXXXXXX``中，而后会被拷贝至用户输入的路径中，并删除临时日志文件。

### 2. 流程说明

&emsp; &emsp;  本例程定义了3个system: 

- systems::Ramp time: 用于输出时间戳
- systems::TupleGrouper<double, jp_type, jv_type, jt_type, cp_type, Eigen::Quaterniond> tg: 模板类，用于整合数据(最大可以整合9路输入)，根据此处的定义可以知道整合了``double, jp_type,jv_type,cp_type,Quaterniond`` 5种数据。
- systems::PeriodicDataLogger<tuple_type> logger：日志打印的子系统

  TupleGrouper子系统通过将Wam和Ramp两个子系统的部分输出整合，然后将整合的数据作为输出输入到日志系统，子系统关系图如下：

![image-20210813103607294](./example.assets/image-logSystem.png)

### 3. 函数说明

&emsp; &emsp;  主函数的定义及相关注释如下：

```c++
int wam_main(int argc, char** argv, ProductManager& pm, systems::Wam<DOF>& wam) 
{
	BARRETT_UNITS_TEMPLATE_TYPEDEFS(DOF);
	char tmpFile[] = "/tmp/btXXXXXX";//定义日志临时存储文件
	if (mkstemp(tmpFile) == -1) 
    {
		printf("ERROR: Couldn't create temporary file!\n");
		return 1;
	}
	systems::Ramp time(pm.getExecutionManager(), 1.0);
	systems::TupleGrouper<double, jp_type, jv_type, jt_type, cp_type, Eigen::Quaterniond> tg;
	connect(time.output, tg.template getInput<0>());				//将time的系统输出到tg第1个double型数据的输入中
	connect(wam.jpOutput, tg.template getInput<1>());				//将wam的系统jpOutput输出到tg第2个jp_type型数据的输入中
	connect(wam.jvOutput, tg.template getInput<2>());				//将wam的系统jvOutput输出到tg第3个jv_type型数据的输入中
	connect(wam.jtSum.output, tg.template getInput<3>());			//将wam的系统jtSum.output输出到tg第4个jt_type型数据的输入中
	connect(wam.toolPosition.output, tg.template getInput<4>());	//将wam的系统toolPosition输出到tg第5个cp_type型数据的输入中
	connect(wam.toolOrientation.output, tg.template getInput<5>());	//将wam的系统toolOrientation输出到tg第6个Quaterniond型数据的输入中

	typedef boost::tuple<double, jp_type, jv_type, jt_type, cp_type, Eigen::Quaterniond> tuple_type;
	const size_t PERIOD_MULTIPLIER = 1;
	systems::PeriodicDataLogger<tuple_type> logger(
			pm.getExecutionManager(),
			new log::RealTimeWriter<tuple_type>(tmpFile, PERIOD_MULTIPLIER * pm.getExecutionManager()->getPeriod()),
			PERIOD_MULTIPLIER);//初始化日志类，将日志打印路径传入，输入类型传入

	time.start();//开启time类的输入
	connect(tg.output, logger.input);//将tg的输出链接到日志类的输入
	printf("Logging started.\n");

	// Wait for the user to press Shift-idle
	pm.getSafetyModule()->waitForMode(SafetyModule::IDLE);

	logger.closeLog();	//关闭日志输入
	printf("Logging stopped.\n");

	log::Reader<tuple_type> lr(tmpFile);
	lr.exportCSV(argv[1]);//导出日志文件到用户输入的路径下
	printf("Output written to %s.\n", argv[1]);
	std::remove(tmpFile);//删除临时存储文件

	return 0;
}
```

#### 3.1 int mkstemp(char * template)

&emsp; &emsp;  ``mkstemp()``用来建立唯一的临时文件. 参数template 所指的文件名称字符串中最后六个字符必须是XXXXXX. Mkstemp()会以可读写模式和0600 权限来打开该文件, 如果该文件不存在则会建立该文件. 打开该文件后其文件描述词会返回. 文件顺利打开后返回可读写的文件描述词. 若果文件打开失败则返回NULL, 并把错误代码存在errno 中.

#### 3.2 PeriodicDataLogger类说明

&emsp; &emsp;  ``PeriodicDataLogger``的主要功能是用于日志的记录，该类将``log::RealTimeWriter``和``ExecutionManager``封装在一起，从而可以保证日志的实时打印，其子成员主要包含了日志写(``operate()``)和日志关闭(``closeLog()``)的功能。其日志写和关的功能主要是调用log库中的``RealTimeWriter``类中的`` putRecord()``进行日志的锁、写操作，然后关闭日志。

![image-20211119155428360](./example.assets/ex07_1.jpg)
#### 3.3 exportCSV（const char* outputFileName）

&emsp; &emsp;  通过``std::ofstream`` 文件系统将临时文件中的日志导出到用户设置的文件中。

```
template<typename T, typename Traits>
inline void Reader<T, Traits>::exportCSV(const char* outputFileName)
{
	std::ofstream ofs(outputFileName);
	exportCSV(ofs);
	ofs.close();
}
```

