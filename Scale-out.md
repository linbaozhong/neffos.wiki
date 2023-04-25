通过 [StackExchange](https://godoc.org/github.com/kataras/neffos#StackExchange) 扩展接口及其补全器是在neffos v0.0.6实现的功能。

在用户的功能请求[*](https://github.com/kataras/neffos/issues/3)后做出的，有以下五个提交：

1. [New feature: Scale-out using Redis built-in StackExchange implementation](https://github.com/kataras/neffos/commit/4de9b6608fc914beceeb7eedbd2ab1680635b094)
2. [Add the ability to register and use more than one StackExchange](https://github.com/kataras/neffos/commit/860a59d280a8e5cf08530ba24b8be6c1d7da0f39)
3. [Add nats StackExchange and scale-out example](https://github.com/kataras/neffos/commit/71e5a09d0259bb81a596689aa6b465e377311c26)
4. [Add nats support for the new Server.Ask method](https://github.com/kataras/neffos/commit/8a180aaefd6fc330389781e1f015be63e6ea43f7)
5. [Add redis support for the new Server.Ask method](https://github.com/kataras/neffos/commit/9cdddc462c27cdbd6477c3763765755d43587968)
6. [Export nats subject prefix](https://github.com/kataras/neffos/commit/6b65bc4914fe654a648e8081fedc3ac4518be635)

扩展一个neffos应用程序可以通过增加三行额外的代码来实现（！）。

1. 导入`github.com/kataras/neffos/stackexchange/redis`或`nats`。
2. 初始化StackExchange，例如：`exc := redis.NewStackExchange(...)`。
3. 就在server := neffos.New之后添加`server.UseStackExchange(exc)`。

每个StackExchange都包含自己的配置。

**它如何工作**

1. 连接到neffos命名空间的每个客户都订阅了一个channel/subject，并在命名空间断开时取消订阅。
2. 每次neffos的[Broadcast](https://godoc.org/github.com/kataras/neffos#Server.Broadcast)被调用时，消息直接进入注册的[StackExchange.Publish](https://github.com/kataras/neffos/blob/9cdddc462c27cdbd6477c3763765755d43587968/stackexchange.go#L26-L28)方法，该方法注意将消息发布到正确的channel/subject，所以订阅者可以得到关于这个消息的通知。
3. 3.每次订阅者收到新消息的通知时，其[Conn.Write](https://godoc.org/github.com/kataras/neffos#Conn.Write)就负责将该消息派发到客户端。
4. 同样的模式用于一对一的消息传递和[Server.Ask](https://godoc.org/github.com/kataras/neffos#Server.Ask)。

当你的某个neffos应用程序有多个独立托管的neffos服务器，并且你希望你的应用程序能够与所有这些neffos服务器作为一个整体进行通信时，可以使用这个功能。

**下一步**

* [[Scale out using Redis]]
* [[Scale out using Nats]]
