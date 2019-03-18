## WebSocket 是 HTML5 开始提供的一种在单个 TCP 连接上进行全双工通讯的协议。

WebSocket 使得客户端和服务器之间的数据交换变得更加简单，允许服务端主动向客户端推送数据。在 WebSocket API 中，浏览器和服务器只需要完成一次握手，两者之间就直接可以创建持久性的连接，并进行双向数据传输。
![websocket](https://github.com/2735551038/tech-recorder/blob/master/ws.png)

## WebSocket 协议本质上是一个基于 TCP 的协议。

为了建立一个 WebSocket 连接，客户端浏览器首先要向服务器发起一个 HTTP 请求，这个请求和通常的 HTTP 请求不同，包含了一些附加头信息，其中附加头信息"Upgrade: WebSocket"表明这是一个申请协议升级的 HTTP 请求，服务器端解析这些附加的头信息然后产生应答信息返回给客户端，客户端和服务器端的 WebSocket 连接就建立起来了，双方就可以通过这个连接通道自由的传递信息，并且这个连接会持续存在直到客户端或者服务器端的某一方主动的关闭连接。

## WebSocket 事件

| 事件  | 事件处理程序 | 描述 |
| ------------- | ------------- | ------------- |
| open  | Socket.onopen  | 连接建立时触发  |
| message	  | Socket.onmessage  | 客户端接收服务端数据时触发  |
| error	| Socket.onerror	| 通信发生错误时触发  |
| close	| Socket.onclose	| 连接关闭时触发  |

## WebSocket 方法
| 方法  | 描述 |
| ------------- | ------------- |
| Socket.send()  |  使用连接发送数据  |
| Socket.close() |  关闭连接  |

## Demo Javascript code
```Javascript
// 初始化一个 WebSocket 对象
var ws = new WebSocket("ws://localhost:9998/echo");

// 建立 web socket 连接成功触发事件
ws.onopen = function () {
  // 使用 send() 方法发送数据
  ws.send("发送数据");
  alert("数据发送中...");
};

// 接收服务端数据时触发事件
ws.onmessage = function (evt) {
  var received_msg = evt.data;
  alert("数据已接收...");
};

// 断开 web socket 连接成功触发事件
ws.onclose = function () {
  alert("连接已关闭...");
};
```
SpringBoot
```XML
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-websocket</artifactId>
    </dependency>
```


## Stomp协议
 STOMP 的消息根据前缀的不同分为三种。如下，以 /app 开头的消息都会被路由到带有@MessageMapping 或 @SubscribeMapping 注解的方法中；以/topic 或 /queue 开头的消息都会发送到STOMP代理中，根据你所选择的STOMP代理不同，目的地的可选前缀也会有所限制；以/user开头的消息会将消息重路由到某个用户独有的目的地上。
![](https://github.com/2735551038/tech-recorder/blob/master/stomp.png)

## /app 开头 Demo
```Java
  @MessageMapping("/hello")
  @SendTo("/topic/hello")
  public Greeting stompHandle(Greeting greeting){
      logger.info("接收到消息：" + Greeting .getMessage());
      Greeting s = new Greeting ();
      s.setMessage("Hello!");
      return s;
  }
```
@MessageMapping 指定目的地是“/app/marco”（“/app”前缀是隐含的，因为我们将其配置为应用的目的地前缀）

## 以/user开头

for example when a user attempts to subscribe to "/user/queue/position-updates", the destination may be translated to "/queue/position-updatesi9oqdfzo" yielding a unique queue name that does not collide with any other user attempting to do the same. Subsequently when messages are sent to "/user/{username}/queue/position-updates", the destination is translated to "/queue/position-updatesi9oqdfzo".
The default prefix used to identify such destinations is "/user/".

UserDestinationMessageHandler implement append sessionid