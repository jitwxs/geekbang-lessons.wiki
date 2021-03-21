#### 作业要求

**需求一（必须）**

- 整合 https://jolokia.org/ ，实现一个自定义 JMX MBean，通过 Jolokia 做 Servlet 代理

**需求二（选做）** 

- 继续完成 Microprofile config API 中的实现扩展 

  - 扩展 org.eclipse.microprofile.config.spi.ConfigSource 实现，包括 OS 环境变量
  - 扩展 org.eclipse.microprofile.config.spi.Converter 实现，提供 String 类型到简单类型
- 通过 org.eclipse.microprofile.config.Config 读取当前 应用名称
  - 应用名称 property name = "application.name"

#### 验证方式

切换分支并打包运行项目

```shell
git checkout homework/0313

cd projects/stage-0/user-platform

mvn clean install

java -jar xxx.jar
```

**验证 Jolokia Servlet 代理打印 MBean 信息**

（1）访问以下 URL，获取 MBean 信息

```
http://127.0.0.1:8080/jolokia/read/org.geektimes.projects.user.management:type=User
```

（2）期望输出

```json
{"request":{"mbean":"org.geektimes.projects.user.management:type=User","type":"read"},"value":{"Email":"mercyblitz@gmail.com","User":{"password":"******","phoneNumber":"abcdefg","name":"小马哥","id":1615697565957,"email":"mercyblitz@gmail.com"},"PhoneNumber":"abcdefg","Id":1615697565957,"Name":"小马哥","Password":"******"},"timestamp":1615697607,"status":200}
```

（3）登录 JConsole 后修改 org.geektimes.projects.user.management:type=User 的属性值。

（4）重新执行第（1）步，发现输出结果同步发生修改。

**验证 OS 环境变量及 Converter**

访问形如下方的 URL，将尝试从 `os env` --> `system properties` -->  `application.properties` 中读取配置信息（越往后优先级越高），并支持类型转换（Converter）

```java
http://127.0.0.1:8080/config/read?key=NUMBER_OF_PROCESSORS&class=java.lang.Integer
```

在我的电脑中输出结果如下：

```
Default Success !
Message: {executeClass=class java.lang.Integer, result=12, requestKey=NUMBER_OF_PROCESSORS, requestClass=java.lang.Integer}
```

**验证读取当前应用名称**

访问如下 URL，将读取配置 application.name

```
http://127.0.0.1:8080/config/read?key=application.name&class=java.lang.String
```

期望输出结果如下：

```
Default Success !
Message: {executeClass=class java.lang.String, result=user-web-read-from-system-properties, requestKey=application.name, requestClass=java.lang.String}
```

尝试去除 `org.geektimes.configuration.microprofile.config.source.impl.SystemPropertiesConfigSource#loadConfigs` 中的优先级测试配置，再次访问该 URL，将会返回 `microprofile-config.properties` 中的配置。如下所示：

```
Default Success !
Message: {executeClass=class java.lang.String, result=user-web-read-from-microprofile-config.properties, requestKey=application.name, requestClass=java.lang.String}
```