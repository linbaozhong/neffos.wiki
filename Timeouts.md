Neffos提供了一个`neffos.Namespaces`和`neffos.Events`结构的包装器来处理自定义的写和读的deadtimes/timeouts，它就是[neffos.WithTimeout](https://github.com/kataras/neffos/blob/59b8198b7dd028b9b34ec1f72ce9c09f9638a76a/conn_handler.go#L57-L68)。

它的轮廓看起来像这样：

```go
// WithTimeout完成了`ConnHandler`接口。
// 可用于注册命名空间和事件，或者只是在一个空的命名空间上注册事件，并有读和写的超时。
//
// 参见`New`和`Dial`。
type WithTimeout struct {
    ReadTimeout  time.Duration
    WriteTimeout time.Duration

    Namespaces Namespaces
    Events     Events
}
```

设置超时很容易，你只需用`neffos.WithTimeout`来代替`var events = neffos.Namespaces{"namespace": neffos.Events: ...}`，这样就可以了：

```go
var events = neffos.WithTimeout {
    ReadTimeout:  60 * time.Second,
    WriteTimeout: 60 * time.Second,

    Namespaces: neffos.Namespaces {
        "namespace": neffos.Events {
            "onMyEvent": func(c *neffos.NSConn, msg neffos.Message) error {
                // [...]
            },
        },
    },
}
```

**or** 为空的命名空间：

```go
var events = neffos.WithTimeout {
    ReadTimeout:  60 * time.Second,
    WriteTimeout: 60 * time.Second,

    Events: neffos.Events {
        "onMyEvent": func(c *neffos.NSConn, msg neffos.Message) error {
            // [...]
        },
    },
}
```

```go
websocketServer := neffos.New(gobwas.DefaultUpgrader, events)
```

```go
websocketClient, err := neffos.Dial(
    context.Background(),
    gobwas.DefaultDialer,
    "ws://localhost:8080/echo",
    events,
)
```

当然，你可以根据服务器和客户端使用的 "Upgrader "和 "Dialer "实现来提供这些超时，即[gorilla](https://github.com/kataras/neffos/blob/59b8198b7dd028b9b34ec1f72ce9c09f9638a76a/gorilla/upgrader.go#L16)的实现有 "ReadTimeout "和 "WriteTimeout "可选字段，你可以在自定义的 "gorilla/websocket.Upgrader "结构中设置，但如果你想在连接处理器级别（命名空间、事件）中使用通用方法来设置自己的超时，则使用 "neffos.WithTimeout"。
