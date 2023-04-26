Neffos 有一个完全不同的、更有效的广播方式，相比之下，替代方案通常会阻碍整个连接列表，结果是只要有信息在广播，就没有一个新的客户端可以连接或断开，这对于大规模的系统来说是不可接受的。Neffos 的广播系统不需要阻断**。

正如我们在[[Getting Started]]部分所看到的，一个客户端不能直接与其他的客户端通信，他们只能通过服务器进行通信。因此，唯一的广播者是服务器本身。为了向所有连接发送消息，我们使用`Server#Broadcast(exceptConnID, neffos.Message{..})`。

##消息广播

当我们想**广播一个传入的消息时，除了发送此消息的客户端**，通过一个事件，我们使用下面的片段：


```go
neffos.Events {
    "onSomething": func(c *neffos.NSConn, msg neffos.Message) error {
        if !c.Conn.IsClient() {
            c.Conn.Server().Broadcast(c, msg)
            return nil
        }

        // [...]
    },
}
```

现在，你可以想象，我们可以把任何`neffos.Message`作为输入参数传给`Server#Broadcast`方法。消息的数据结构看起来像这样：

```go
type Message struct {
    Namespace string
    Room string
    Event string

    Body []byte
    Err error

    To string

    // [...]
}
```

向连接到 "default"命名空间内的特定房间的一组连接发射一个带有特定消息体的特定远程事件：

```go
// [websocketServer := neffos.New...]

websocketServer.Broadcast(nil, neffos.Message{
    Namespace: "default", // <-
    Event: "toThatEvent", // <-
    Room: "room1",        // <-
    Body: []byte("the data"),
})
```

让我们看看如何向一个**特定的连接**广播消息。要向一个特定的连接发送消息，你需要知道它的ID，并把它设置到`Message.To`字段，让我们假设这个ID是`"X-User-1"`。

```go
// [websocketServer := neffos.New...]

websocketServer.Broadcast(nil, neffos.Message{
    Namespace: "default", // <-
    Event: "toThatEvent", // <-
    Body: []byte("the data"),
    To: "X-User-1",       // <-
})
```

> 第一个参数设置消息是否应该广播给所有**除外**的人，即`neffos.Exclude("connectionID")`或一个`Conn实例`。因此，如果它是nil，它将根据其连接的命名空间和房间（如果有的话）向所有连接的连接广播。

当你可以访问连接时，另一种方法是通过其`Conn#Emit`或`Conn#Write`向特定的客户端发送消息。

有一个`Server.SyncBroadcaster`选项字段。如果设置为true，将改变默认行为，当`Server.StackExchange`为nil（或`Server.UseStackExchange`未被使用）时，将同步`Server.Broadcast`调用。当[[StackExchange|scale-out]]被使用时，这个字段被忽略，发布的消息由Redis或Nats正确处理。

## 在events之外执行连接动作

除了 "Server#Broadcast"，你可以使用 "Server#Do "方法，**阻断新的连接**，从服务器端对连接执行操作。

```go
//循环所有连接并触发 "fn"，通过这个方法，调用者可以在事件回调之外的连接上做任何他们想做的事情，但要确保这些操作不需要很长时间来完成，因为它延迟了新进入的连接。如果 "async "为真，那么这个方法就不会阻塞程序的流程。
Do(fn func(*Conn), async bool)
```

例如，要强制断开事件回调之外的命名空间的所有客户端，你可以使用以下代码：

```go
// [websocketServer := neffos.New...]

websocketServer.Do(func(c *neffos.Conn){
    c.Namespace("default").Disconnect(context.Background())
}, false)

log.Printf("%d clients are forcely disconnected from 'default' namespace by the server.",
    websocketServer.GetTotalConnections())
```

> `Server#GetTotalConnections` 方法返回活动的客户连接总数。

或者完全强制关闭连接：

```go
// [websocketServer := neffos.New...]

websocketServer.Do(func(c *neffos.Conn){
    c.Close()
}, false)

log.Println("all clients are terminated by the server.")
```