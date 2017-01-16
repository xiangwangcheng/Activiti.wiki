activiti 流程图显示中文乱码问题：

1. 按照网上的解决方案，在activiti的配置xml文件中添加中文支持
        <property name="activityFontName" value="宋体"/>  
        <property name="labelFontName" value="宋体"/> 

（在bootstrap.yml文件中如下：
spring:
  activiti:
    activity-font-name: 宋体
    label-font-name: 宋体
）

2. 结果出现在Windows上跑应用没有问题，在Linux（CentOS）上有问题

3.最后把Windows/fonts/SIMSUN.TTC 拷贝到/usr/lib/jvm/java-8-oracle/jre/lib/fonts/fallback/下 解决了问题。
  或者把Windows/fonts/SIMSUN.TTC 拷贝到/usr/shared/fonts/chiniese下也能解决问题