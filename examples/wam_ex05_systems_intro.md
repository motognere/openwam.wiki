## ex05_systems_intro --- “系统”概念演示

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex05_systems_intro
./ex05_systems_intro
```

Libbarrett库存在“系统”的概念，系统如同一个控制框图中的每一个方框，有输入和输出。“系统”内的算法是运行在实时控制里的，其定义是由用户写在System::operate()函数中的。Libbarett已经内置了很多“系统”，在barrett/systems/路径下。“系统”的operate()函数并不是用来被直接调用的，而是通过systems::ExecutionManager来处理运行哪一个“系统”的operate()。

本例中，创建了一个“系统”用于计算以下多项式，
$$
result = c[0] + c[1]*x + c[2]*x^2 + ... + c[n]*x^n
$$
其中x 为给定的输入值，c是一个数组向量.

### 2. 相关函数说明

函数首先定义了一个coeff的double型容器，声明了一个执行器的句柄

```c++
int main() 
{
	double coeffArray[] = { 1.0, 2.0, 3.0 };
	std::vector<double> coeff(coeffArray,
			coeffArray + sizeof(coeffArray) / sizeof(double));//定义了一个double型容器的coeff

	systems::ManualExecutionManager mem;//声明了一个执行器的句柄

	systems::ExposedOutput<double> eoSys;
	PolynomialEvaluator peSys(coeff);
	systems::PrintToStream<double> printSys(&mem, "Result: ");//系统的初始化

	systems::connect(eoSys.output, peSys.input);//将系统eoSys的输出传输到系统peSys的输入
	systems::connect(peSys.output, printSys.input);//将系统peSys的输出传输到打印系统printSys的输入


	eoSys.setValue(-1.0);//设置系统eoSys的输入并赋值给系统peSys作为输入
	mem.runExecutionCycle();//执行系统peSys::operate()函数,系统printSys::operate()函数
	eoSys.setValue(-0.5);
	mem.runExecutionCycle();
	eoSys.setValue(0.0);
	mem.runExecutionCycle();
	eoSys.setValue(0.5);
	mem.runExecutionCycle();
	eoSys.setValue(1.0);
	mem.runExecutionCycle();
	return 0;
}
```



用户自定义的执行函数 `peSys::operate() `

```c++
virtual void operate() 
{
    const double& x = input.getValue();  // Pull data from the input
    result = 0.0;
    
    // Operate on the input value and state
    for (int i = coeff.size()-1; i >= 0; --i)
    {
        result = coeff[i] + x*result;
    }
    outputValue->setData(&result);  // Push data into the output
}
```

