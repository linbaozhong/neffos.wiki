我们已经看到了如何声明和连接到命名空间，但还缺少细节。在本节中，你将学习如何禁止客户端连接到一个命名空间，以及命名空间到底是什么。

下面是我们对 "命名空间 "这个词的含义的列表。

1. 每个连接可以连接到一个或多个命名空间。
2. 命名空间应该是静态的，并且应该在服务器和客户端都进行声明（如果客户不愿意连接到服务器的一些命名空间，可以忽略这些命名空间）。
3. 客户端应该连接到一个命名空间，即使它的名字是空的`""`。
4. 客户端和服务器通过其 "OnNamespaceConnect"、"OnNamespaceConnected "和 "OnNamespaceDisconnect "内置事件通知每个命名空间的连接和断开。
5. 客户端可以要求服务器连接到一个命名空间。
6. 服务器可以要求客户端连接到一个命名空间。
7. 服务器和客户端可以通过它们的 "OnNamespaceConnect -> return err != nil "接受或拒绝客户端或服务器对命名空间的连接。
8. 客户端可以要求服务器断开与一个命名空间的连接。
9. 服务器可以强行断开客户端与命名空间的连接。

```go
// blocks until connect in both sides.
nsConn, err := conn.Connect(ctx, "namespace") 
```

```go
nsConn.Emit("event", body)
// nsConn.Conn.Write(neffos.Message{
//     Namespace: "namespace",
//     Event:     "event",
//     Body:      body,
// })
```

```go
nsConn.Disconnect(ctx)
```

继续阅读关于[[Rooms]]。
