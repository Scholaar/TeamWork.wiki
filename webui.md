## 运行方法
- 安装nodejs
- cd进入目录（webui）
- 运行 `npm install` ，如果运行缓慢请进行换源
- 运行 `npm run dev` 打开连接即可

## API文档
> 在mesg字段里的内容会直接对用户输出，所以不需要输出内容就不要填这个字段，示例`mesg: ""`  
> 身份验证是bearer token  
> **暂定** websocket会在请求时带上wstoken参数，以达到鉴权目的  
> 开发时需要将`webui\src\utils\request.js`中的`baseURL: 'https://mock.apifox.com/m1/3545050-0-default'`改为对应api地址，具体请求可以请求已有的链接，可以实现模拟数据返回，登录时只要用户名是admin就可以登录。  
> **暂定** 匹配界面文件在`webui\src\views\PlayRoomView.vue`里，ws地址也在里面改。（当前版本必须运行websocket服务器才能进行演示，虽然开起来也只是进度条走一下，然后等满了跳转页面）
## POST 登录

POST /api/login

> Body 请求参数

```json
{
  "name": "string",
  "password": "string"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 否 |none|
|» name|body|string| 是 |none|
|» password|body|string| 是 |none|

> 返回示例

> 成功

```json
{
  "code": "200",
  "mesg": "登录成功",
  "data": {
    "token": "token114514"
  }
}
```

> 没有权限

```json
{
  "code": "401",
  "mesg": "账号或密码错误",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|没有权限|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|string|true|none||none|
|» mesg|string|true|none||none|
|» data|object|true|none||none|
|»» token|string|false|none||none|

状态码 **401**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|string|true|none||none|
|» mesg|string|true|none||none|
|» data|object|true|none||none|
|»» token|string|true|none||none|

## POST 注册

POST /api/register

> Body 请求参数

```json
{
  "name": "s",
  "email": "s",
  "password": "s"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 否 |none|
|» name|body|string| 是 |none|
|» email|body|string| 是 |none|
|» password|body|string| 是 |none|

> 返回示例

> 成功

```json
{
  "code": "200",
  "mesg": "注册成功",
  "data": {}
}
```

> 参数错误

```json
{
  "code": "422",
  "mesg": "注册失败",
  "data": {}
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|
|422|[Unprocessable Entity](https://tools.ietf.org/html/rfc2518#section-10.3)|参数错误|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|string|true|none||none|
|» mesg|string|true|none||none|
|» data|object|true|none||none|

状态码 **422**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» code|string|true|none||none|
|» mesg|string|true|none||none|
|» data|object|true|none||none|

## websocket测试
nodejs服务器，需要ws依赖，具体怎么运行问gpt
```js
const WebSocket = require('ws');
const url = require('url');

const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws, req) => {
  const parameters = url.parse(req.url, true);
  const token = parameters.query.wstoken;
  console.log(token);

  let number = 0;
  const interval = setInterval(() => {
    if (number <= 10) {
      ws.send(JSON.stringify({ "num": number }));
      number++;
    } else {
      clearInterval(interval);
    }
  }, 5000);
});

console.log('Server started on port 8080');
```