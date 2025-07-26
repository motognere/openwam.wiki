## WAM System Class



### Composition of "System"

![](wam_system_class.assets/system_class.png)



### Convert  Algorithm into "System"







### connect()函数



```cpp
template<typename T>
void connect(System::Output<T>& output, System::Input<T>& input)
{
	boost::lock_guard<thread::Mutex> inputLg(input.getEmMutex());
	boost::lock_guard<thread::Mutex> outputLg(output.getEmMutex());


	assert( !input.isConnected() );

	input.output = &output;
	output.inputs.push_back(input);

	input.pushExecutionManager();
}
```

