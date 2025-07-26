

在讯飞开放平台注册并建立应用（[链接](https://www.xfyun.cn/doc/platform/quickguide.html#%E7%AC%AC%E4%BA%8C%E6%AD%A5-%E5%88%9B%E5%BB%BA%E6%82%A8%E7%9A%84%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%BA%94%E7%94%A8-%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8%E6%9C%8D%E5%8A%A1))，然后进入应用[链接](https://console.xfyun.cn)，左侧列出了讯飞提供的所有模块，点击任意一个，在右边提供了不同平台的下载链接，进入最下面”聚合SDK下载页“，可以将所有需要的模块打包下载。此时生成的SDK包已经与用户该应用的APPID绑定了，因此开放平台会根据试用情况显示剩余服务量。

在应用中提交唤醒词



由于原程序已与SDK捆绑，试用过期时，需要用新的账户替换。因此，对原有程序需要做以下替换，

- 替换libs文件夹

- 用新的appid替换代码中login_params的赋值

- 用SDK包中的/bin/msc/替换msc/文件夹

- 替换user/lib里的so文件

将wam_interaction.launch文件中和vision相关的两行注释掉，

```xml
 <!--
 <node pkg="wam_interaction" type="vision_interaction" name="vision_interaction" output="screen"/> 
 <include file="$(find vino_launch)/launch/pipeline_people_estun_demo.launch" /> 
 -->
```



tts（text to speech）





