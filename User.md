[[_TOC_]]


### 1.1 登录

#### URL

`/login`

#### Method

`POST`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |
| 1 | username | 用户名 | string | 用户名 | Y |
| 2 | password | 密码 | string | 无 | Y |


3. 请求头
```
Content-Type:application/json
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
      "data": {
        }
    }
    ```
> 登录成功后，token会放在response headers里面，根据Authentication-Info即可获取

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```

### 1.2 获取用户信息

#### URL

`/user/info `

#### Method

`GET`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |

3. 请求头
```
Content-Type:application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJhdXRob3JpdGllcyI6ImdlbmVyYWwiLCJzdWIiOiJ6aG91d2VpbGkiLCJleHAiOjE1MzI2ODAyOTV9.5VYe6gJnhRCoPFeHj7Yt-Odg-gTOOGB-WwBEI9SaGGP9UMHrjWkHtWezrCky7oexnhUo1ZMwiaDnNeGaE1Fx7w
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
      "data": {
          "id": 590183896415694848, --用户id
          "upperUserId": 590183316561555456,  --上级管理员id
          "username": "bpc_agent",  --用户名
          "role": 3, --角色 1.超级管理员 2.管理员 3.商务
          "inviteCode": "123456",  --邀请码
          "createdTime": "2019-06-18T03:20:06", --注册时间
       }
    }
    ```

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```
### 1.3 新增用户

#### URL

`/user/add`

#### Method

`POST`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |
| 2 | username | 用户名 | string | 无 | Y |

3. 请求头
```
Content-Type:application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJhdXRob3JpdGllcyI6ImdlbmVyYWwiLCJzdWIiOiJ6aG91d2VpbGkiLCJleHAiOjE1MzI2ODAyOTV9.5VYe6gJnhRCoPFeHj7Yt-Odg-gTOOGB-WwBEI9SaGGP9UMHrjWkHtWezrCky7oexnhUo1ZMwiaDnNeGaE1Fx7w
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
      "data": {
        }
    }
    ```

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```
### 1.4 忘记密码/修改密码

#### URL

`/user/editPwd`

#### Method

`POST`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |
| 1 | password | 旧密码 | string | 6-16位 数字，英文字母，符号 | Y |
| 2 | new_password | 新密码 | string | 6-16位 数字，英文字母，符号 | Y |


3. 请求头
```
Content-Type:application/json
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJhdXRob3JpdGllcyI6ImdlbmVyYWwiLCJzdWIiOiJ6aG91d2VpbGkiLCJleHAiOjE1MzI2ODAyOTV9.5VYe6gJnhRCoPFeHj7Yt-Odg-gTOOGB-WwBEI9SaGGP9UMHrjWkHtWezrCky7oexnhUo1ZMwiaDnNeGaE1Fx7w
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
      "data": {
        }
    }
    ```

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```

### 1.4 查询管理员/商务列表

#### URL

`/user/userList`

#### Method

`GET`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |
| 1 | limit | 页面行数 | Integer | 无 | 不必，默认`20`  |
| 2 | offset | limit*(页码-1) | Integer | 无 | 不必，默认`0`  |


3. 请求头
```
Content-Type:application/json
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
        "data": {
        "items": [
            {
                "username": "yansai_agent", --用户名
                "role": 3,  --用户橘色
                "inviteCode": "325421",  --邀请码
                "createdTime": "2019-06-17 14:27:42"  --创建时间
            },
            {
                "username": "yansai_admin",
                "role": 2,
                "inviteCode": "",
                "createdTime": "2019-06-17 14:26:39"
            }
        ],
        "page": {
            "cur_page": 1,
            "page_size": 20,
            "total_page": 1,
            "total_row": 1
        },
        "last_updated_time": "2019年06月02日 14:06:47"
        }
    }
    ```

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```

### 1.5 查询用户会员列表

#### URL

`/user/memberList`

#### Method

`GET`

#### Request Body

&nbsp;
    **参数列表**
&nbsp;

| **序号** | **名称** | **说明** | **类型** | **范围** | **是否必需** | 
| --- | --- | --- | --- | --- | --- |
| 1 | limit | 页面行数 | Integer | 无 | 不必，默认`20`  |
| 2 | offset | limit*(页码-1) | Integer | 无 | 不必，默认`0`  |


3. 请求头
```
Content-Type:application/json
```

### 1.2 Http响应

1. 正常响应

    a. HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Header)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": 200,
      "msg": "OK",
        "data": {
        "items": [
            {
                "id": 582333251421700096,  --用户id
                "phone": "15138900902",  -用户手机号
                "username": "bpc",  --用户名
                "role": 0,  --用户角色 0.普通用户 1.会员
                "inviteCode": "123456",
                "credit": 98728,  --会员积分
                "createdTime": "2019-05-27T11:24:26",  --注册时间
            }
        ],
        "page": {
            "cur_page": 1,
            "page_size": 20,
            "total_page": 1,
            "total_row": 1
        },
        "last_updated_time": "2019年06月02日 14:06:47"
        }
    }
    ```

2. 异常响应

    a.HTTP状态码(Http Status Code)
    ```
    200
    ```

    b. HTTP响应头(Response Headers)
    ```
    Content-Type:application/json
    ```

    c. HTTP响应体(Response Entity)
    ```
    {
      "code": xxx,
      "msg": "",
      "data": {}
    }
    ```