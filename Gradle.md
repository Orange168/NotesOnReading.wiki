#### 加速Android Studio/Gradle构建
**OS configuration path**
- `Linux:` /home/\<username\>/.gradle/
- `Mac :` /Users/\<username\>/.gradle/ 
- `Windows:` C:\Users\<username>\.gradle 

**Gradle.properties Performance**

Under `.gradle` directory  for example Linux `~/.gradle/gradle.properties`,if not exits make it . 
```
org.gradle.jvmargs=-Xmx768m
org.gradle.java.home=/path/to/jvm
# Project-wide Gradle settings.
# IDE (e.g. Android Studio) users:
# Settings specified in this file will override any Gradle settings
# configured through the IDE.
# For more details on how to configure your build environment visit
# http://www.gradle.org/docs/current/userguide/build_environment.html
# The Gradle daemon aims to improve the startup and execution time of Gradle.
# When set to true the Gradle daemon is to run the build.
# TODO: disable daemon on CI, since builds should be clean and reliable on servers
org.gradle.daemon=true
# Specifies the JVM arguments used for the daemon process.
# The setting is particularly useful for tweaking memory settings.
# Default value: -Xmx10248m -XX:MaxPermSize=256m
org.gradle.jvmargs=-Xmx2048m #最大堆大小 
-XX:MaxPermSize=512m  #设置持久代最大值
-XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
# When configured, Gradle will run in incubating parallel mode.
# This option should only be used with decoupled projects. More details, visit
# http://www.gradle.org/docs/current/userguide/multi_project_builds.html#sec:decoupled_projects
org.gradle.parallel=true
# Enables new incubating mode that makes Gradle selective when configuring projects. 
# Only relevant projects are configured which results in faster builds for large multi-projects.
# http://www.gradle.org/docs/current/userguide/multi_project_builds.html#sec:configuration_on_demand
org.gradle.configureondemand=true
```
[[1] JVM系列三:JVM参数设置、分析][JVM系列三:JVM参数设置、分析]

**Android studio Gradle settings**
	
Setting --> compiler --> VM Options
![](http://news.oneapm.com/content/images/2015/11/clipboard3.png)
```java
-Xmx1024m
-XX:MaxPermSize=128m
-XX:+HeapDumpOnOutOfMemoryError
-Dfile.encoding=UTF-8
```
**Command performance**

`gradle    --daemon --parallel --offline`


[JVM系列三:JVM参数设置、分析]: http://www.cnblogs.com/redcreen/archive/2011/05/04/2037057.html " JVM系列三:JVM参数设置、分析"