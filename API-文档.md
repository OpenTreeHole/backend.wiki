# HTTP API

API 文档位于 Postman 上，项目成员可以 [点击链接](https://app.getpostman.com/join-team?invite_code=72913adf8f58879111be6567038da700) 加入 Postman

由于 Postman 免费版一个团队最多只有三个人，建议调整为后端一人 + 前端一人 + APP 一人，或者共享账号使用

# websocket API

由于 Postman 目前可以保存 websocket API，你可以在 Team Workspace 的 OpenTreeHole-websocket 这个 Collection 下找到它们

## 鉴权

未鉴权的请求将被拒绝连接。

鉴权方式有两种：
1. 添加与 HTTP 相同的 Authorization header
2. 将 token={{token}} 编码在 query string 中

由于原生 js 的 websocket 客户端无法添加请求头，故提供了第二种鉴权方式，考虑到生产环境中 websocket 都通过 TLS 传输，方法2理论上是安全的。

## websocket 获取通知

连接至 wss://{{host}}/ws/notification 以获取通知推送

### 数据格式
所有发送和接收的数据都应为 JSON 格式，对于未以 JSON 发送的数据，连接将关闭。
服务端发送 Message 对象
```json
{
        "message_id": 9,
        "message": "你的帖子被修改了",
        "code": "modify",
        "data": "Floor 对象",
        "has_read": false,
        "time_created": "2021-10-04T19:34:03.356480+08:00"
}
```
### 接收数据

连接建立时服务端会先发送一条 { "message": "未读消息"}，随后按升序依次发送用户未读的消息

### 发送数据

#### 获取通知

```json
{
    "action": "get",
    "id": 1,			// 可选，如有 id 则为获取单个，获取单个时不受 unread 字段影响
    "unread": false		// 可选，true 为获取所有，false 为获取未读，默认为 false
}
```

返回：message 对象或 message 数组

#### 阅读通知
```json
{
    "action": "read",
    "id": 1
}
```

返回：message 对象


#### 标注未读
```json
{
    "action": "unread",
    "id": 1
}
```

返回：message 对象

#### 清空未读
```json
{
    "action": "clear"
}
```

返回：{'message': '所有未读消息已清空'}