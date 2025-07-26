参考：C++ Primer Plus

---

In example cpp files, the macro below can be often used,

```cpp
BARRETT_UNITS_TEMPLATE_TYPEDEFS(DOF);
```

This macro is defined in units.h L105, and can be extended to a series of data type for robot control,

```cpp
#define BARRETT_UNITS_TYPEDEFS(dimension)  \
	typedef ::barrett::math::Matrix<dimension,dimension> sqm_type;  \
	typedef ::barrett::math::Vector<dimension>::type v_type;  \
	typedef ::barrett::units::JointTorques<dimension>::type jt_type;  \
	typedef ::barrett::units::JointPositions<dimension>::type jp_type;  \
	typedef ::barrett::units::JointVelocities<dimension>::type jv_type;  \
	typedef ::barrett::units::JointAccelerations<dimension>::type ja_type;  \
	BARRETT_UNITS_FIXED_SIZE_TYPEDEFS
```

For example, jt_type is related to JointTorques,

```cpp
template<int R> struct JointTorques {

	/// Result of the metafunction

	typedef typename math::Vector<R, JointTorques<R> >::type type;

};
```

It's not allowed to create template typedef in C++. This will be compiled into errors. But you can define a typedef within a struct template.

Here, math is a namespace defined in matrix.h L35. The math::Vector is a struct containing only one typedef, similar to JointTorques.

```cpp
template<int R, typename Units = void>
struct Vector {
	typedef math::Matrix<R,1, Units> type;
};
```

Accordingly, the math::Vector<R, JointTorques<R> >::type can be expanded to math::Matrix<R,1, JointTorques<R>>. 

Units is passed as parameter to identify unit type, so that types can be matched when overloading operator=. It will prompt error if JointTorques variable is assigned with JointPositions value.

The math::Matrix class is derived from Eigen::Matrix as seen from matrix.h L41.

```cpp
class Matrix : public Eigen::Matrix<double, R,C, (C==1 && R>1) ? Eigen::ColMajor : Eigen::RowMajor>{
    
}
```

Here, C is equal to 1, thus, it is ColMajor Matrix.

---
string类 (4.3)
```cpp
#include <string>
```

char数组和string类的联系和区别

允许直接复制
```cpp
string str1;
string str2;
str1 = str2;
```
用+来直接拼接string

---
函数模板可以重载 (8.5.1)
```cpp
// original template - swap number
template <typename T>
void Swap(T &a, T &b);
// new template - swap array
template <typename T>
void Swap(T *a, T *b, int n);
```
typename用于向后兼容，C++98之前使用class。
&a，表示函数内可直接使用形参a，并修改内容，与使用指针等价


什么时候应使用引用、什么时候应使用指针呢？什么时候应按值传递呢？下面是一些指导原则：

- 对于使用传递的值而不作修改的函数。

    - 如果数据对象很小，如内置数据类型或小型结构，则按值传递。 
    - 如果数据对象是数组，则使用指针，因为这是唯一的选择，并将指针声明为指向const的指针。 
    - 如果数据对象是较大的结构，则使用const指针或const引用，以提高程序的效率。这样可以节省复制结构所需的时间和空间。 
    - 如果数据对象是类对象，则使用const引用。类设计的语义常常要求使用引用，这是C++新增这项特性的主要原因。因此，传递类对象参数的标准方式是按引用传递。 
- 对于修改调用函数中数据的函数：
    - 如果数据对象是内置数据类型，则使用指针。如果看到诸如fixit（&x）这样的代码（其中x是int），则很明显，该函数将修改x。 
    - 如果数据对象是数组，则只能使用指针。 
    - 如果数据对象是结构，则使用引用或指针。 
    - 如果数据对象是类对象，则使用引用。

```cpp
decltype(x) w; // 使w与x的数据类型相同
```

```cpp
int & rodents = rats; // creat an alias for rats
int * prats = &rats; // & takes address here
```
&在cpp有另一个含义，用来声明引用（8.2）。rodents与rats的地址和值均相同。
声明引用时必须初始化。

---
```cpp
template <> void Swap<job>(job &, job &);
template <> void Swap(job &, job &);
```
即对某一类job，只有两个参数的输入，前面定义的模板都无法适用，又不想改变函数名，可以采用显示具体化（explicit specialization）的方法。

非模板函数>显示具体化>常规模板

---
构造函数constructor的名称和类名相同，但通过函数重载，可以创建多个同名的构造函数，条件是每个函数的特征标（参数列表）都不同。
```cpp
Puck::~Puck()
{
}
```
class destructor (10.3.4 in contrast with class constructor)

---
```cpp
void show() const; // declaration
void stock::show() const{ // definition

}
```
const成员函数（10.3.5.6），确保调用对象不被修改。
要类方法不修改调用对象，就应将其声明为const。

---
每个成员函数（包括构造函数和析构函数）都有一个this指针（10.4）。this指针指向调用对象。如果方法需要引用整个调用对象，则可以使用表达式*this。

在函数的括号后面使用const限定符将this限定为const，这样将不能使用this来修改对象的值。

---

```cpp
std::vector<Puck*> pucks;
```
declare a vector object "pucks"
the element number is 0
the element type is pointer to Puck

```cpp
pucks.push_back(p);
```
vector::push_back() inserts new element at the end of vector and increases size of vector by one.

---

[Member initialization in constructors](www.cplusplus.com/doc/tutorial/classes)
```cpp
Puck::Puck(const bus::CommunicationsBus& _bus, int _id) :
	bus(_bus), id(_id), vers(-1), role(-1), type(PT_Unknown), effectiveType(PT_Unknown)
{
	if ((id & NODE_ID_MASK) != id) {
		throw std::invalid_argument("Puck::Puck(): Invalid Node ID.");
	}

	updateRole();
	updateStatus();
}
```
This is equivalent to
```cpp
Puck::Puck(const bus::CommunicationsBus& _bus, int _id) {bus=_bus; id=_id;}

Puck::Puck(const bus::CommunicationsBus& _bus, int _id) : bus=(_bus) {id=_id;}

```

---
为什么需要友元？（10.3）-> 与运算符号重载有关 -> 引申出非成员函数如何访问类的私有数据 -> 友元函数

```cpp
friend Time operator*(double m, const Time &t); // goes in class declaration
Time operator*(double m, const Time &t){ // friend not used in definition

}

```
---
在system.h, class System::Output里，对inputs的定义如下，

```cpp
typedef boost::intrusive::list_member_hook<> connected_hook_type;
connected_hook_type connectedHook;

typedef boost::intrusive::list<Input<T>, boost::intrusive::member_hook<Input<T>, typename Input<T>::connected_hook_type, &Input<T>::connectedHook> > connected_input_list_type;

connected_input_list_type inputs;
```

上面的程序等价于

```cpp
// inside System::Input class
typedef boost::intrusive::list_member_hook<> connected_hook_type;
connected_hook_type connectedHook; // intrusive list member hook

// inside System::Output class
typedef boost::intrusive::member_hook<Input<T>, // list element type
typename Input<T>::connected_hook_type, // hook type
&Input<T>::connectedHook>  // System::Input class hook member
MemberHookOption; // hook option
typedef list<Input<T>,  // list element type
MemberHookOption> connected_input_list_type; // intrusive list type
connected_input_list_type inputs; // intrusive list
```
boost intrusive container (https://blog.csdn.net/zuolj/article/details/78876591)

boost intrusive list container is used for creating *connected_input_list_type*. There are two types of hooks: base hooks and member hooks. Here, member hooks are used, the *MemberHookOption* is used to configure the list.

non intrusive list: list struct containing class member
intrusive list: class member containing list pointers

---
c++ [iterator](https://www.cprogramming.com/tutorial/stl/iterators.html)
https://www.geeksforgeeks.org/iterators-c-stl/

---

tuple_grouper-helper.h L68,

```cpp
private:	detail::InputHolder<
				NUM_INPUTS, T0, T1, T2, T3, T4, T5, T6, T7, T8, T9> inputs;
```

`detail::InputHolder` is a recursive inheritance template class, this line will generate a series of classes, given NUM_INPUTS=4,

```cpp
InputHolder<3, T0, T1>
InputHolder<2, T0, T1>
InputHolder<1, T0, T1>
```

while `InputHolder<1, T0, T1>` is defined in L93.

Thus, come back to ex08_teach_and_play.cpp L54,

```cpp
systems::TupleGrouper<double, jp_type> jpLogTg;
```

Inside tuple_grouper.h L68,

```cpp
private:	detail::InputHolder<
				NUM_INPUTS, T0, T1, T2, T3, T4, T5, T6, T7, T8, T9> inputs;
```

is equivalent to `private:	detail::InputHolder<2, double, jp_type> inputs;`. 

This will generate 2 instantiated classes before defining object `inputs`,

```
InputHolder<2, double, jp_type>
InputHolder<1, double, jp_type>
```

The constructor of `TupleGrouper` in L73 initiates `inputs` with `this`as constructor parameter (see tuple_grouper-helper.h L64). `InputHolder<2, double, jp_type>` contains one member input of type `System::Input<typename boost::tuples::element<1, tuple_type>::type>` (equivalent to `System::Input<double>`).

tuple_basic.hpp:

```
typename tuples::element<N,T>::type gets the type of the Nth element ot T, first element is at index 0
```

System::Input is a template, its specified type for input is set the same as the 0th element type of tuple_type, which is T0.



There is a template function defined inside class `TupleGrouper`,

```cpp
template<size_t N>
	Input<typename boost::tuples::element<N, tuple_type>::type >& getInput() {
		return inputs.template getInput<N>();
	}
```



