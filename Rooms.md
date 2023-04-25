Neffos 支持一个连接的命名空间下的无限数量的房间。

1. 每个连接到命名空间的连接可以加入一个或多个房间。
2. 房间是动态的。
3. `Server#Broadcast(Message {Namespace: ..., Room: ...})`向连接到特定`Namespace:Room'的所有客户端发送数据。
4. 客户端和服务器可以要求远程端加入房间，通过`OnRoomJoin`和`OnRoomJoined`获得通知。
5. 客户端和服务器可以要求远程端离开一个房间，通过 "OnRoomLeave "和 "OnRoomLeft "获得通知。
6. 客户端和服务器可以通过`OnRoomJoin -> return err != nil'拒绝远程请求加入房间。
7. 7. 客户端和服务器可以通过 "OnRoomLeave -> return err != nil "来禁止远程请求离开房间。

```go
// blocks until join in both sides.
room, err := nsConn.JoinRoom(ctx, "room")
```

```go
room.Emit("event", body)
// room.NSConn.Conn.Write(neffos.Message{
//     Namespace: "namespace",
//     Room:      "room",
//     Event:     "event",
//     Body:      body,
// })
```

```go
room.Leave(ctx)
```
