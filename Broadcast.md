Neffos 有一个完全不同的、更有效的广播方式，相比之下，替代方案通常会阻碍整个连接列表，结果是只要有信息在广播，就没有一个新的客户端可以连接或断开，这对于大规模的系统来说是不可接受的。Neffos 的广播系统不需要阻断**。

正如我们在[[Getting Started]]部分所看到的，一个客户端不能直接与其他的客户端通信，他们只能通过服务器进行通信。因此，唯一的广播者是服务器本身。为了向所有连接发送消息，我们使用`Server#Broadcast(exceptConnID, neffos.Message{..})`。

##消息广播

当我们想**广播一个传入的消息时，除了发送此消息的客户端，**通过一个事件，我们使用下面的片段：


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

Let's see how we can broadcast a message to a **specific connection**. To send a message to a specific connection you need to know its ID and set it to the `Message.To` field, let's assume that ID is `"X-User-1"`.

```go
// [websocketServer := neffos.New...]

websocketServer.Broadcast(nil, neffos.Message{
    Namespace: "default", // <-
    Event: "toThatEvent", // <-
    Body: []byte("the data"),
    To: "X-User-1",       // <-
})
```

> The first parameter sets whether a message should be broadcasted to all **except this**, i.e `neffos.Exclude("connectionID")` or a `Conn instance`. So, if it's nil it broadcasts to all connected connections based on their connected Namespace and Room (if any).

Another way to send a message to a particular client when you have access to the connection is by its `Conn#Emit` or `Conn#Write`.

There is a `Server.SyncBroadcaster` option field. If set to true, changes the default behavior and synchronizes `Server.Broadcast` calls when `Server.StackExchange` is nil (or `Server.UseStackExchange` is not used). When [[StackExchange|scale-out]] is used then this field is ignored, published messages are correctly handled by Redis or Nats.

## Perform connection actions outside of events

Except `Server#Broadcast` you can use the `Server#Do` method, **which blocks new connections**, to execute actions on connections from the server side.

```go
// Do loops through all connected connections and fires the "fn", with this method
// callers can do whatever they want on a connection outside of a event's callback,
// but make sure that these operations are not taking long time to complete
// because it delays the new incoming connections.
// If "async" is true then this method does not block the flow of the program.
Do(fn func(*Conn), async bool)
```

For example to force-disconnect all clients from a namespace outside of an event callback you can use the following code:

```go
// [websocketServer := neffos.New...]

websocketServer.Do(func(c *neffos.Conn){
    c.Namespace("default").Disconnect(context.Background())
}, false)

log.Printf("%d clients are forcely disconnected from 'default' namespace by the server.",
    websocketServer.GetTotalConnections())
```

> `Server#GetTotalConnections` method returns the total number of active client connections.

Or to force-close the connections entirely:

```go
// [websocketServer := neffos.New...]

websocketServer.Do(func(c *neffos.Conn){
    c.Close()
}, false)

log.Println("all clients are terminated by the server.")
```


