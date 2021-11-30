由于 Postman 目前无法保存 websocket API，将有关信息记录在这里。

## websocket 获取通知

### 连接与鉴权

连接至 wss://{{host}}/ws/notification 以获取通知推送，未鉴权的请求将被拒绝连接。

鉴权方式有两种：
1. 添加与 HTTP 相同的 Authorization header
2. 将 token={{token}} 编码在 query string 中

由于原生 js 的 websocket 客户端无法添加请求头，故提供了第二种鉴权方式，考虑到生产环境中 websocket 都通过 TLS 传输，方法2理论上是安全的。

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
#### 未读消息
连接建立时服务端会先发送一条 { "message": "未读消息"}，随后按升序依次发送用户未读的消息
