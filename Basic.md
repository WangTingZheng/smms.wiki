# Basic

## 安装
在项目的`pom.xml`中添加：

```xml
<dependency>
  <groupId>com.wangtingzheng.api</groupId>
  <artifactId>smms</artifactId>
  <version>1.0.1</version>
</dependency>
```
然后执行：

```xml
mvn install
```

## 配置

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