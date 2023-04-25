正如我们在[[Getting Started]]部分看到的那样，client（或server）也可以在应用流程的任何地方阻塞/等待并捕获来自远程端的响应，你并不局限于异步事件驱动的API。这两种方法和风格都是在一个典型的、普通的、应用程序中使用。

## The Conn Ask

当你可以访问你想询问的连接值时，使用这个方法。

`Conn.Ask`和`NSConn.Ask`方法正是这样做的。

在本节中，你将学习如何创建一个问答流程，以及如何管理传入的远程事件错误，还记得吗？事件回调也可以返回一个`error`。

在这个例子中，为了简单起见，我们将把客户端设定为提问和服务器回复的角色，但这也可以转换为一个双向的流程，每个`NSConn`和`Conn`的方法都可以被服务器和客户端使用。

这个应用相当简单，客户端将提供一个日期`月-日-年`，服务器将回复是否是工作日，或者日期对工作无效，是休息日或者提供的时间格式无效。

## Create & run the Server

让我们通过定义我们的服务器端来深入了解。

```go
const namespace = "default"

var errDayOff = errors.New("day off")

func runServer() {
    websocketServer := neffos.New(
        gorilla.DefaultUpgrader,
        neffos.Namespaces{
            namespace: neffos.Events{
                "workday": func(c *neffos.NSConn, msg neffos.Message) error {
                    date := string(msg.Body)
                    t, err := time.Parse("01-02-2006", date)
                    if err != nil {
                        return err
                    }

                    weekday := t.Weekday()

                    if weekday == time.Saturday || weekday == time.Sunday {
                        return errDayOff
                    }

                    responseText := fmt.Sprintf("it's %s, do your job.", weekday)
                    return neffos.Reply([]byte(responseText))
                },
            },
        })

    router := http.NewServeMux()
    router.Handle("/", websocketServer)

    log.Println("Serving websockets on localhost:8080")
    log.Fatal(http.ListenAndServe(":8080", router))
}
```

## Create & run the Client

继续我们的客户端。

```go
func runClient() {
    // Make the client error-aware of the `errDayoff`
    // If that's missing the `Message.Err.Error() string` would still match it
    // but comparison of err == errDayOff wouldn't be a valid one.
    neffos.RegisterKnownError(errDayOff)

    ctx := context.Background()

    client, err := neffos.Dial(ctx,
        gorilla.DefaultDialer,
        "ws://localhost:8080",
        // Empty events because client does not need an event callback in this case.
        // The client is only uses the `Ask` method which allows the caller
        // to manage the response manually even if a local event is not registered at all.
        neffos.Namespaces{namespace: neffos.Events{}},
    )
    if err != nil {
        panic(err)
    }

    c, err := client.Connect(ctx, namespace)
    if err != nil {
        panic(err)
    }

    fmt.Println("Please specify a date of format: mm-dd-yyyy")

    for {
        fmt.Print(">> ")
        var date string
        fmt.Scanln(&date)

        response, err := c.Ask(ctx, "workday", []byte(date))
        if err != nil {
            if err == errDayOff {
                // >> 06-29-2019
                // it's a day off!
                fmt.Println("it's a day off!")
            } else {
                // >> 13-29-2019
                // error received: parsing time "13-29-2019": month out of range
                fmt.Printf("error received: %v\n", err)
            }

            continue
        }

        // >> 06-24-2019
        // it's Monday, do your job.
        fmt.Println(string(response.Body))
    }
}
```

请注意，在事件驱动的API中，错误管理的方式也是一样的。代替`response, [err] := c.Ask(..)`的是`err`错误被存储在传入的`Message.Err`字段中，这是一个快速查看：

```go
func onSomething(c *neffos.NSConn, msg neffos.Message) error {
    if msg.Err != nil {
        if msg.Err == errDayOff {
            // [handle errDayoff...]
        }
    }
}
```

在[[Errors]]部分阅读更多内容。

## The Server Ask

当你使用这个方法时：

* 你不能访问你想要的连接值，或
* 想等待可能由其他neffos服务器提供服务的客户端的回复（当你的应用程序是[scale-out](Scale-out)）。

Server.Ask "方法与 "Server.Broadcast "类似，但它会阻断直到响应、
来自一个特定的连接（当`"msg.To"`被填充）或
或来自第一个将回复此 "msg "的连接。

1. 接受一个截止日期的上下文作为其第一个输入参数。
2. 第二个参数是请求信息，它应该被发送到一个特定的命名空间：事件，如`Conn/NSConn.Ask`。

```go
Ask(ctx context.Context, msg Message) (Message, error)
```

客户事件示例：

```go
"onAsk": func(c *neffos.NSConn, msg neffos.Message) error {
    return neffos.Reply([]byte("I am fine"))
}
```

**Usage**

```go
response, err := websocketServer.Ask(context.TODO(), neffos.Message{
    // To:     toConnID,
    Namespace: namespace,
    Event:     "onAsk",
    Body:      []byte("how are you?"),
})
if err != nil {
    // [handle err...]
}
```

response.Body将是 `[]byte("I am fine")`.
