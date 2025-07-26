## ROS 接口

### 1. WAM接口

节点启动

```bash
roslaunch wam_node wam_node.launch
```



### 1.1 Topic

#### 1.1.1 发布(advertise)

|     话题名称      |                           消息类型                           |           描述            |
| :---------------: | :----------------------------------------------------------: | :-----------------------: |
| /wam/joint_states | [sensor_msgs::JointState](http://docs.ros.org/en/api/sensor_msgs/html/msg/JointState.html) | 发布wam机械臂各个关节状态 |
|     /wam/pose     | [geometry_msgs::PoseStamped](https://docs.ros.org/en/api/geometry_msgs/html/msg/PoseStamped.html) | 发布机械臂末端工具的位姿  |
|  /wam/trajectory  | [nav_msgs::Path](http://docs.ros.org/en/api/nav_msgs/html/msg/Path.html) |     发布空间运动轨迹      |



#### 1.1.1 订阅(subscribe)

| 话题名称          | 消息类型             | 参数说明                                                     | 描述                 |
| ----------------- | -------------------- | ------------------------------------------------------------ | -------------------- |
| /wam/cart_vel_cmd | wam_msgs::RTCartVel  | float32[3] direction  位移矢量方向<br />float32    magnitude 线速度大小 | 空间速度控制         |
| /wam/ortn_vel_cmd | wam_msgs::RTOrtnVel  | float32[3] angular float32    旋转轴  <br /> magnitude 角速度大小 | 机械臂的角速度转动   |
| /wam/jnt_vel_cmd  | wam_msgs::RTJointVel | float32[] velocities 每个关节的角速度                        | 机械臂关机速度控     |
| /wam/jnt_pos_cmd  | wam_msgs::RTJointPos | float32[] joints 每个关节的关节角<br />float32[] rate_limits 每个关节的限位 | 机械臂的关节位置控制 |
| /wam/cart_pos_cmd | wam_msgs::RTCartPos  | float32[3] position 设置目标位置(笛卡尔空间)<br />float32[3] rate_limits 控制机械臂运动的频率限制 | 解析被空间位置控制   |



### 1.2 Service

#### 1.2.1 提供的服务接口

| 服务名称            | 消息类型              | 参数说明                                                     | 作用                     |
| ------------------- | --------------------- | ------------------------------------------------------------ | ------------------------ |
| /wam/gravity_comp   | wam_srvs::GravityComp | bool gravity #重力补偿，true代表开启，false代表不开启<br /> --- | 进行重力补偿             |
| /wam/go_home        | std_srvs::Empty       | 空消息                                                       | 回到初始位置             |
| /wam/hold_joint_pos | wam_srvs::Hold        | bool hold #保持关节位置，true代表开启，false代表取消保持 <br /> --- | 保持关节位置             |
| /wam/hold_cart_pos  | wam_srvs::Hold        | bool hold #保持末端位置，true代表开启，false代表取消保持 <br /> --- | 保持末端的位置           |
| /wam/hold_ortn      | wam_srvs::Hold        | bool hold #保持末端姿态，true代表开启，false代表取消保持<br /> --- | 保持末端姿态             |
| /wam/joint_move     | wam_srvs::JointMove   | float32[] joints 各个关节角输入<br /> --- <br />bool moveDone 是否完成移动 | 移动到固定的关节角位置   |
| /wam/pose_move      | wam_srvs::PoseMove    | [geometry_msgs/Pose pose](https://docs.ros.org/en/api/geometry_msgs/html/msg/Pose.html) 空间位姿<br />--- | 移动末端到到空间固定位姿 |
| /wam/cart_move      | wam_srvs::CartPosMove | float32[3] position 空间位置<br />---                        | 移动末端到固定的空间位置 |
| /wam/ortn_move      | wam_srvs::OrtnMove    | float32[4] orientation  空间姿态(四元数表示)<br />---        | 移动末端到固定的空间姿态 |
| /wam/set_jtpos_pid  | wam_srvs::SetJtPosPID | float32[] kp  比例系数<br />float32[] ki 积分系数 <br />float32[] kd 微分系数<br />--- | 设置关节控制的PID参数    |



### 2. 夹爪控制接口

#### 2.1 Service

提供的服务接口

| 服务名称            | 消息类型                 | 参数说明                                         | 作用                   |
| ------------------- | ------------------------ | ------------------------------------------------ | ---------------------- |
| /bhand/open_grasp   | std_srvs::Empty          | 空消息                                           | 伸展手掌               |
| /bhand/close_grasp  | std_srvs::Empty          | 空消息                                           | 握紧手掌               |
| /bhand/open_spread  | std_srvs::Empty          | 空消息                                           | 张开手指               |
| /bhand/close_spread | std_srvs::Empty          | 空消息                                           | 合拢手指               |
| /bhand/finger_pos   | wam_srvs::BHandFingerPos | float32[3] radians 每个手指弯曲的弧度 <br />---  | 手指弯曲到固定弧度     |
| /bhand/grasp_pos    | wam_srvs::BHandGraspPos  | float32 radians  手掌张合到设定弧度<br />---     | 手掌张合到设定弧度     |
| /bhand/spread_pos   | wam_srvs::BHandSpreadPos | float32 radians  手掌张开到固定弧度<br />---     | 手掌张开到设定弧度     |
| /bhand/finger_vel   | wam_srvs::BHandFingerVel | float32[3] velocity  每个手指弯曲的速度<br />--- | 手指以设定速度进行弯曲 |
| /bhand/grasp_vel    | wam_srvs::BHandGraspVel  | float32 velocity 张开速度 <br />---              | 以设定速度张开手掌     |
| /bhand/spread_vel   | wam_srvs::BHandSpreadVel | float32 velocity 张开速度 <br />---              | 以设定速度张开手指     |

