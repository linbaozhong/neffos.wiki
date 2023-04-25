Neffos 应该在Go的低级websocket实现后面运行。开发者可以完全控制，使用她/他自己的或者包装一个现有的。Neffos带有两个内置的低级websocket实现，用于升级传入的http连接或通过Go拨号websocket服务器（注意，neffos也提供了Nodejs和Browser的客户端，参见[neffos.js项目]（https://github.com/kataras/neffos.js）了解）。在[[安装]]过程中会自动为你下载这两个可选依赖项。

1. [github.com/gorilla/websocket](https://github.com/gorilla/websocket) 
    * 当服务器想使用gorilla/websocket.Upgrader进行升级时，或者当客户想使用gorilla/websocket.Dialer进行拨号时。
2. [github.com/gobwas/ws](https://github.com/gobwas/ws)
    * 当服务器想要使用gobwas/ws.HTTPUpgrader进行升级，或者当客户端想要使用gobwas/ws.Dialer进行拨号时。

Neffos 通过以下子包提供了一个简单的方法来适应这些：

1. [github.com/kataras/neffos/gorilla](https://github.com/kataras/neffos/tree/master/gorilla)
    * DefaultUpgrader
    * Upgrader(websocket.Upgrader) neffos.Upgrader
    * DefaultDialer
    * Dialer(dialer *websocket.Dialer, requestHeader http.Header) neffos.Dialer
2. [github.com/kataras/neffos/gobwas](https://github.com/kataras/neffos/tree/master/gobwas)
    * DefaultUpgrader
    * Upgrader(upgrader ws.HTTPUpgrader) neffos.Upgrader
    * DefaultDialer
    * Dialer(dialer ws.Dialer) neffos.Dialer

然而，可以包装一个现有的或实现你自己的，并将其传递给neffos服务器和/或neffos客户端。

`neffos.New`接受一个 [neffos.Upgrader](https://github.com/kataras/neffos/blob/cba8bdc529df9f6c646ddab6ab768b6bde50af5d/server.go#L18).

```go
type Upgrader func(w http.ResponseWriter, r *http.Request) (Socket, error)
```

`neffos.Dial`接受一个 [neffos.Dialer](https://github.com/kataras/neffos/blob/cba8bdc529df9f6c646ddab6ab768b6bde50af5d/client.go#L58).

```go
type Dialer func(ctx context.Context, url string) (Socket, error)
```

"Upgrader "和 "Dialer "都应该返回一个有效的 [neffos.Socket](https://github.com/kataras/neffos/blob/cba8bdc529df9f6c646ddab6ab768b6bde50af5d/conn.go#L15-L26).

```go
Socket interface {
    // NetConn returns the underline net connection.
    NetConn() net.Conn
    // Request returns the http request value.
    Request() *http.Request
    // ReadData reads binary or text messages from the remote connection.
    ReadData(timeout time.Duration) (body []byte, err error)
    // WriteBinary sends a binary message to the remote connection.
    WriteBinary(body []byte, timeout time.Duration) error
    // WriteText sends a text message to the remote connection.
    WriteText(body []byte, timeout time.Duration) error
}
```

**使用方法**

```go
package server

import (
    "github.com/kataras/neffos"
    "github.com/kataras/neffos/gorilla"
)

func main() {
    server := neffos.New(gorilla.DefaultUpgrader, events)
    // [...]
}

```

```go
package client

import (
    "context"

    "github.com/kataras/neffos"
    "github.com/kataras/neffos/gorilla"
)

func main() {
    client, err := neffos.Dial(context.Background(), gorilla.DefaultDialer, events)
    // [...]
}

```