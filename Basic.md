# 基础

## 安装
在项目的`pom.xml`中添加：

```xml
<dependency>
  <groupId>com.wangtingzheng.api</groupId>
  <artifactId>smms</artifactId>
  <version>1.0.3</version>
</dependency>
```
然后执行：

```xml
mvn install
```

如果遇到打包Artifacts后无法找到本包的情况,请前往：
```
File->Project Sturcture->Artifacts->Output layout->Add->Extracted Directory
```
从Extracted Directory选择：
```
C:/users/username/.m2/repository/com/wangtingzheng/api/smms/特定的版本
```

## 配置用户信息
您需要配置您的SMMS信息以便程序能够与SMMS的服务器发生互动，到目前为止，本项目支持三种配置方法，1.0.3以前的版本只支持第一种配置方法
1. 在用户根目录添加json配置文件；
2. 直接输入用户名、密码、key；
3. 输入json配置文件的地址

### 在根目录放置配置文件

在您的用户根目录，也就是`C:\users\username`下添加一个叫`smms.json`的文件，它的格式如下：

```json
{
  "para":
  {
    "username": "******",  //sm.ms的账户名称
    "password": "*************" //sm.ms的账户密码
  },
  "header":
  {
    "Authorization": "****************" // sm.ms的账户token
  }
}
```

当你想要进行一些操作时，您可以用：
```java
Account account = new Account();
```
来创建一个用户
### 直接输入

您可以在创建`Account`对象的时候，直接依次传入用户名、密码、key，它们都是String类型的：

```java
Account account = new Account("username","password","key");
```

### 输入配置文件地址


您可以在创建`Account`对象的时候，直接传入配置文件地址，json文件的格式与上面提到的一致，它是String类型的：

```java
Account account = new Account("json path here");
```

我们以后的所有操作都要使用这个账户对象。