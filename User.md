# 用户相关

在执行具体的动作之前，你需要先新建一个用户对象，具体的方法请参考[基础](./Basic)页面，有了对象之后，您需要新建一个用户api对象并且传入账户对象来执行具体的操作：

```java
Account account = new Account(); //具体的实现看基础页面
UserApi userApi = new UserApi(account);
```
使用`uesrApi.functionName()`的方式来调用，这个函数将会返回一个JSON格式的response

## 获取用户信息

### 调用函数

```java
public  JSONObject getProfile()
```

### Success 200

| 字段           | 类型    | 描述                                     |
| :------------- | :------ | :--------------------------------------- |
| success        | Boolean | 请求是否成功                             |
| code           | String  | 请求状态码                               |
| message        | String  | 信息                                     |
| data           | Object  | 数据                                     |
| username       | String  | smms用户名                               |
| email          | String  | smms注册邮箱                             |
| role           | String  | 用户组名称                               |
| group_expire   | String  | 用户组到期事件                           |
| email_verified | Number  | 邮箱激活状态（0 为未激活， 1 为已激活）. |
| disk_usage     | String  | 账户硬盘容量                             |
| disk_usage_raw | Number  | 磁盘RAW使用（Byte）.                     |
| disk_limit     | String  | 账户硬盘限制                             |
| disk_limit_raw | Number  | 磁盘RAW限制（Byte）.                     |
| RequestId      | String  | Request ID.                              |

### Success-Response

```json
{
    "code":"success",
    "data":
    {
        "disk_limit_raw":5368709120,
        "role":"user",
        "group_expire":"0000-00-00",
        "email_verified":1,
        "disk_usage_raw":6087169,
        "disk_usage":"5.81 MB",
        "disk_limit":"5.00 GB",
        "email":"***********@***.com",
        "username":"*****"
    },
    "RequestId":"A******************6CC0A328AC",
    "success":true,
    "message":"Get user profile success."
}
```

## 获取用户token

### 调用函数

```java
public JSONObject getToken()
```

### Success 200

| 字段      | 类型    | 描述                 |
| :-------- | :------ | :------------------- |
| success   | Boolean | Request status.      |
| code      | String  | Request status code. |
| message   | String  | Message.             |
| data      | Object  | data.                |
| token     | String  | API Token.           |
| RequestId | String  | Request ID.          |

### Success-Response

```json
{
    "success": true,
    "code": "success",
    "message": "Get API token success.",
    "data": {
        "token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
    },
    "RequestId": "8DCED45B-5E9F-43B1-90C6-29D562F250D5"
}
```