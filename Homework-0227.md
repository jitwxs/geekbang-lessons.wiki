#### 作业要求

- 通过自研 Web MVC 框架实现一个用户注册（`/register`），forward 到一个成功的页面（JSP 用法）
- 通过 Controller -Service -Repository 实现 （数据库实现）
- （非必须）JNDI 的方式获取数据库源 DataSource

#### 验证方式

（1）切换分支并打包运行项目

```shell
git checkout homework/0227

cd projects/stage-0/user-platform

mvn clean install

java -jar xxx.jar
```

（2）访问注册页面

```shell
http://127.0.0.1:8080/register
```

（3）注册成功后跳转至成功页面
