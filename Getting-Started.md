Neffos提供了一个全面的API来工作。服务器和客户端之间的API和关键词是相同的。

下面是你将使用的流程的一个快速概要：

[[_assets/ascii_outline.png|_assets/ascii_outline.txt]]

所有的功能在服务器和客户端连接之间始终是同步的，每一方都会得到突变的通知。

终端开发者可以实现对诸如`Conn#Connect`、`Conn#Ask`、`NSConn#Disconnect`、`NSConn#Ask`、`NSConn#JoinRoom`、`Room#Leave`等动作的最后期限。
与远程端响应有关的方法接受`context.Context`作为其第一个参数。

### 拨号

1. 客户端连接是通过`neffos.Dial`（或javascript端的`neffos.dial`）方法初始化的。
2. 服务器可以通过其 "server.OnConnect -> return err != nil "回调，以错误的方式拒绝任何进入的客户端。


### 通过事件发送数据

1. `Emit`发送数据并发射一个特定的事件回给远程。
2. 一个客户端不能直接与其他的客户端通信。
3. 服务器是唯一能够向一个或多个客户端发送消息的。
4. 要向所有客户端发送数据，请使用`Conn.Server().Broadcast`方法。如果它的第一个参数不是nil，那么它将向所有的人发送数据，除了那个连接ID。

---------

现在，让我们开始在服务器和客户端之间建立一个小的echo应用。客户端将发送一些东西，服务器将以"echo back:"为前缀进行响应。

假设我们把服务器和客户端都放在同一个项目（或包）中。

创建一个新的`echo.go`文件。

```go
package main
```

导入 "neffos "go包，以及可选的 "log "标准go包，以帮助我们打印收到的信息。

```go
import (
    "log"

    "github.com/kataras/neffos"
)
```

## 注册 events

传入的事件是通过回调来捕获的。回调声明是一种`func(*neffos.NSConn, neffos.Message) error`的类型。

注意，在这个例子中，我们在客户端和服务器端共享同一个事件的回调，根据你的应用程序的要求，你可能想把这些events分开。

```go
func onEcho(c *neffos.NSConn, msg neffos.Message) error {
    body := string(msg.Body)
    log.Println(body)

    if !c.Conn.IsClient() {
        // this block will only run on a server-side callback.
        newBody := append([]byte("echo back: "), msg.Body...)
        return neffos.Reply(newBody)
    }

    return nil
}
```

`neffos.Reply`只是一个辅助函数，它向连接写回相同的传入的`neffos.Message`和一个自定义的主体数据。

另外，你可以根据你的应用程序的需要，`Emit'一个远程事件，这就是方法：

```go
c.Emit("echo", newBody)
```

这就等于：

```go
c.Conn.Write(neffos.Message{Namespace: "v1", Event: "echo", Body: newBody})
```

回调是通过 "Namespaces & Events "事件驱动的API注册的。让我们在一个名为 "v1 "的命名空间上添加一个 "echo "事件。请注意，`Events`也可以在没有命名空间的情况下注册，但强烈建议你把它们放在一个非空的命名空间下，以便今后维护。

```go
events := make(neffos.Namespaces)
events.On("v1", "echo", onEcho)
```

**OR**

```go
var events = neffos.Namespaces{
    "v1": neffos.Events{
        "echo": onEcho,
    },
}
```

### 使用一个struct 值

你也可以使用`NewStruct`函数基于Go结构注册事件，该函数返回一个兼容的`neffos.ConnHandler`。像`neffos.Namespaces`一样，`neffos.Events`和`neffos.WithTimeout`可以在`New`和`Dial`包级函数中传递。

示例代码：

请阅读_comments_。

```go
type serverConn struct {
    // 动态字段，在每个新连接到这个命名空间时，都会创建一个新的 "serverConn "实例。
    Conn *neffos.NSConn
    // 一个静态字段是允许的，如果在服务器运行前填写，那么就会在每个新的 "serverConn "实例上设置。
    SuffixResponse string
}

func (c *serverConn) OnChat(msg neffos.Message) error {
    c.Conn.Emit("ChatResponse", append(msg.Body, []byte(c.SuffixResponse)...))
    return nil
}

type clientConn struct {
    Conn *neffos.NSConn
}

func (s *clientConn) ChatResponse(msg neffos.Message) error {
    log.Printf("Echo back from server: %s", string(msg.Body))
    return nil
}
```

```go
func startServer() {
    controller := new(serverConn)
    controller.SuffixResponse = " Static Response Suffix for shake of the example"

    //这将根据结构的方法将结构转换为neffos.Namespaces。
    //如果该结构包含一个 *neffos.NSConn 字段，这些方法可以是 func(msg neffos.Message) error，否则它们应该像任何事件回调一样：
    //func(nsConn *neffos.NSConn, msg neffos.Message) error.
    //如果包含一个*neffos.NSConn类型的字段，那么在每个新的连接到这个名字空间的时候都会创建一个新的控制器，并且静态字段（如果有的话）在运行时与NSConn本身一起设置。
    //如果它是一个静态控制器（不包含NSConn字段），那么它只是将其功能注册为普通的事件，没有性能成本。
    events := neffos.NewStruct(controller).
        //这是对 "default"命名空间的设置，或者你可以在serverConn结构中添加一个`Namespace() string`，或者对于空的命名空间留空。
        SetNamespace("default").
        //可以选择在底层网络连接上设置读和写的期限。
        //在读或写超时后，网络套接字连接被关闭。
        //比如说：
        //如果客户端或服务器在20秒内没有接收或发送任何东西，这个连接将被终止。
        SetTimeouts(20*time.Second, 20*time.Second).
        // 这将把 "OnChat "方法转换为 "Chat "事件。
        SetEventMatcher(neffos.EventTrimPrefixMatcher("On"))

    websocketServer := neffos.New(gobwas.DefaultUpgrader, events)

    log.Println("Listening on: ws://localhost:8080\nPress CTRL/CMD+C to interrupt.")
    log.Fatal(http.ListenAndServe(":8080", websocketServer))
}
```

## 创建 Client

一个neffos（Go）客户端希望有一个兼容的`neffos.Dialer`来拨打neffos websocket服务器。

在neffos的导入语句中，添加两个内置的兼容Upgraders & Dialers中的一个。例如，`neffos/gorilla`子包可以帮助我们将gorilla websocket的实现适应到neffos。

阅读更多关于 [[Upgraders and Dialers|Upgraders-and-dialers]].

```go
import (
    // [...]
    "github.com/kataras/neffos/gorilla"
)
```

创建一个websocket客户端是由`Dial`包级函数完成的。

`Dial`函数接受一个`context.Context`作为其第一个参数，你可以用它来管理拨号超时。

`url`作为其第三个输入参数是我们的websocket服务器等待传入请求的端点，即`ws://localhost:8080/echo`。

创建客户端和服务器的最后一个参数是`ConnHandler`（`Events`或`Namespaces with Events`）。

```go
ctx := context.Background()
client, err := neffos.Dial(ctx, gorilla.DefaultDialer, "ws://localhost:8080/echo", events)
```

## 将客户端连接到一个命名空间

客户端必须连接到一个或多个服务器命名空间（即使一个命名空间是空的`""`），以便初始化它们之间的通信。

让我们把我们的客户端连接到`"v1"`命名空间，然后用`"Greeetings!"`的数据发出远程（在这种情况下，服务器端的）`"echo"`的事件。

```go
c, err := client.Connect(ctx, "v1")
c.Emit("echo", []byte("Greetings!"))
```

客户端的`onEcho'将被触发，它将打印出`echo back'的信息：`echo back: Greetings!`。

注意，事件的发出和发射是异步操作，如果你在它之后立即退出程序，就没有足够的时间来回放服务器端远程发射的`"echo"`事件。

然而，如果你需要阻断直到收到响应，请使用`c.Ask`代替：

```go
responseMessage, err := c.Ask(ctx, "echo", []byte("Greetings!"))
```
在这种情况下，`responseMessage.Body`应该是`[]byte("echo back: Greetings!") `。

## 创建 Server

创建websocket服务器是由`neffos.New`包级函数完成的。

一个neffos服务器希望有一个兼容的`neffos.Upgrader`来将HTTP传入的连接升级为WebSocket。

```go
websocketServer := neffos.New(gorilla.DefaultUpgrader, events)
```

## Run the Server

websocket服务器应该在http端点内运行，因此客户可以连接。我们需要创建一个http web服务器，并添加一个路由，它将使用neffos服务器为传入的请求提供服务和升级。为此，你可以选择标准包[net/http](https://golang.org/pkg/net/http/)和像[iris](https://github.com/kataras/iris)这样的高性能包。

`neffos.Server`完成了`http.Handler`接口。

```go
func (*Server) ServeHTTP(http.ResponseWriter, *http.Request)
```

假设我们希望我们的websocket客户端通过`localhost:8080/echo`端点与我们的websocket服务器通信，请遵循以下指南。

如果你选择`net/http`，这就是你如何将neffos服务器注册到http端点：

```go
import (
    // [...]
    "net/http"
)

func main() {
    // [websocketServer := neffos.New...]
    router := http.NewServeMux()
    router.Handle("/echo", websocketServer)

    http.ListenAndServe(":8080", router)
}
```

**从Conn中访问`http.Request`**:

```go
func(c *neffos.NSConn, msg neffos.Message) error {
    req := c.Conn.Socket().Request()
}
```

否则就使用`go get -u github.com/kataras/iris/v12@latest`终端命令安装iris。
Iris有自己的neffos适配器，它位于`iris/websocket`子包中，我们也需要导入它。

```go
import (
    // [...]
    "github.com/kataras/iris/v12"
    "github.com/kataras/iris/v12/websocket"
)

func main() {
    // [websocketServer := neffos.New...]
    app := iris.New()

    //
    // You can either use the websocketServer.IDGenerator:
    // (http.ResponseWriter, *http.Request) string
    // as expected.
    //
    // However, if you want to use a specific Iris one:
    // func(ctx iris.Context) string
    // set it as a second input argument on the `websocket.Handler` func.
    // irisIDGenenerator = func(ctx iris.Context) string {
    //    return ctx.GetHeader("X-Username")
    // }
    // websocket.Handler(websocketServer, irisIDGenerator)
    //

    app.Get("/echo", websocket.Handler(websocketServer))

    app.Run(iris.Addr(":8080"))
}
```

**从Conn访问`iris.Context`**:

```go
import "github.com/kataras/iris/websocket"

func(c *neffos.NSConn, msg neffos.Message) error {
    ctx := websocket.GetContext(c.Conn)
}
```

## 把它们放在一起

最终的程序，包含服务器和客户端，只有**75行代码**。

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"

    "github.com/kataras/neffos"
    "github.com/kataras/neffos/gorilla"
)

var events = neffos.Namespaces{
    "v1": neffos.Events{
        "echo": onEcho,
    },
}

func onEcho(c *neffos.NSConn, msg neffos.Message) error {
    body := string(msg.Body)
    log.Println(body)

    if !c.Conn.IsClient() {
        newBody := append([]byte("echo back: "), msg.Body...)
        return neffos.Reply(newBody)
    }

    return nil
}

func main() {
    args := os.Args[1:]
    if len(args) == 0 {
        log.Fatalf("expected program to start with 'server' or 'client' argument")
    }
    side := args[0]

    switch side {
    case "server":
        runServer()
    case "client":
        runClient()
    default:
        log.Fatalf("unexpected argument, expected 'server' or 'client' but got '%s'", side)
    }
}

func runServer() {
    websocketServer := neffos.New(gorilla.DefaultUpgrader, events)

    router := http.NewServeMux()
    router.Handle("/echo", websocketServer)

    log.Println("Serving websockets on localhost:8080/echo")
    log.Fatal(http.ListenAndServe(":8080", router))
}

func runClient() {
    ctx := context.Background()
    client, err := neffos.Dial(ctx,gorilla.DefaultDialer,"ws://localhost:8080/echo",events)
    if err != nil {
        panic(err)
    }

    c, err := client.Connect(ctx, "v1")
    if err != nil {
        panic(err)
    }

    c.Emit("echo", []byte("Greetings!"))

    // a channel that blocks until client is terminated,
    // i.e by CTRL/CMD +C.
    <-client.NotifyClose
}
```

**Run it**

```go
$ go run echo.go server
> 2019/06/29 02:24:41 Serving websockets on localhost:8080/echo
> 2019/06/29 02:25:34 Greetings!
```

```go
$ go run echo.go client
> 2019/06/29 02:25:34 echo back: Greetings!
```

Javascript[库](https://github.com/kataras/neffos.js)与Go的客户端方法是一致的。

**1.** 将`neffos.js`库作为模块导入：

```js
const neffos = require('neffos.js');
```

或者在一个HTML脚本标签中：

```html
<script src="https://cdn.jsdelivr.net/npm/neffos.js@latest/dist/neffos.min.js"></script>
```

**2.** 例如，注册事件和拨号：

```js
var events = new Object();
events.echo = function (nsConn, msg) { // "chat" event.
    window.alert(msg.Body);
}

neffos.dial("/echo", { v1: events });
```

_OR_

```js
neffos.dial("/echo", { v1: {
    echo: function (nsConn, msg) { /* [...] */ }
}});
```

一个相当于javascript的客户端看起来是这样的。

```js
try {
    const conn = await neffos.dial("/echo", { v1: {
        echo: function(nsConn, msg) {
            window.alert(msg.Body);
        }
    }});

    const nsConn = await conn.connect("v1");
    nsConn.emit("echo", "Greetings!");

} catch (err) {
    console.log(err);
}
```
