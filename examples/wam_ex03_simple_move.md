## ex03_simple_move --- 移动到指定位置

### 1. 在Ubuntu中运行

```bash
cd ~/libbarrett_examples
cmake .
make ex03_simple_move
./ex03_simple_move
```

本例程与例程2有点类似，主要演示了如何让WAM移动到指定的位置。区别在于例程2是用户进行拖动然后保持位置，而例程3则通过下发指定的关节角、末端位置命令，WAM自行移动。主要包含：

- 移动到固定的关节角位置
- 末端工具移动到指定的空间位置(笛卡尔空间)
- 移动到Home位置

### 2. 具体函数说明

这个例子使WAM移动到用户指定的位置。WAM在任何位置都可以运行，WAM会平缓加速，以一个稳定的速度移动，然后在目标位置停下来，并保持这个位置直到下一个命令。

```mermaid
graph TD
    id0(开启重力补偿)-->id1(打印位置保持功能菜单)
    -->id2{{选择模式}}
    id2-- j -->id31(移动到关节位置)-->id4("调用wam.moveToStr()")
    id2-- p -->id32(移动到工具位置)-->id4
    id4 --> id41("wam.moveto()")
    id2-- h -->id33(移动到Home位置)-->id5("调用wam.moveHome()")
    id2-- default -->id34(什么都不做)-->id6("调用wam.idle()")
    id2-- q/x -->id35(退出)-->id7("调用wam.idle()")-->等待用户按下shift+idle
```
wam.moveHome()和wam.moveToStr()都会调用wam对象的moveTo()函数，这个函数在wam-inl.h中是重载的。实际运行哪个moveTo()，取决于输入的数据类型。