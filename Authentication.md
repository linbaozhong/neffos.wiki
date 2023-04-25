你可以在应用程序的任何状态下，例如在`Server.OnConnect`或通过事件回调，检查认证并强制关闭客户端。推荐的方法是在升级到websocket子协议之前，在HTTP握手时进行，但这真的取决于你的应用程序的流程和要求。

让我们在这里看三个小例子，两个使用`net/http`，一个使用JWT认证和[Iris](https://github.com/kataras/iris)的更实际的例子。

第一个例子很简单，它在websocket服务器的处理程序执行之前，通过使用std`net/http`库的中间件进行认证。

让我们假设`isAuthenticated(r *http.Request) bool`函数是我们检查客户端请求是否被认证的方法。

```go
// [websocketServer := neffos.New...]

router := http.NewServeMux()
router.HandleFunc("/websocket_endpoint", func(w http.ResponseWriter, r *http.Request){
    if !isAuthenticated(r) {
        statusCode := http.StatusUnauthorized // 401.
        http.Error(w, http.StatusText(statusCode), statusCode)
        return
    }

    // 如果成功，继续我们的websocket应用程序。
    websocketServer.ServeHTTP(w,r)
})

http.ListenAndServe(":8080", router)
```

第二个也很简单，我们只是把认证过程移到了`Server.OnConnect`中。你可以通过`Conn.Socket().Request()`获得原始的`http.Request`。

记住，如果`Server.OnConnect`事件返回一个非零的错误，那么服务器就会在其他事情之前立即关闭连接。客户端将通过其`client, err := neffos.Dial(...)`接收这个错误，用于Go客户端和javascript的`neffos.dial(...)`函数的`catch`回调（见下文）。

```go
// [websocketServer := neffos.New...]
websocketServer.OnConnect = func(c *neffos.Conn) error {
    r := c.Socket().Request()
    if !isAuthenticated(r) {
        // this error will return back to
        // the client's `neffos.Dial` fucntion.
        return errors.New("not authenticated")
    }

    // if succeed...
    log.Printf("[%s] connected to the server", c.ID())
    return nil
}
```

```go
// [client, err := neffos.Dial...]
if err != nil {
    // err.Error() == "not authenticated"
    // [handle unauthenticated error...]
}
```

最后，让我们继续看一个使用JWT和Iris的更真实的例子。Iris提供了一个社区驱动的[jwt中间件]（https://github.com/iris-contrib/middleware/tree/master/jwt）来使用。

**1.** 通过执行以下shell命令来安装它：

```sh
$ go get github.com/iris-contrib/middleware/jwt
# and if you don't have Iris installed yet:
$ go get github.com/kataras/iris/v12@latest
```

**2.** 这个例子通过一个`"token"`url参数来提取令牌。经过认证的客户端应该被设计成用签名的令牌来设置。这个中间件有两个方法，第一个是`Serve`方法--它是一个`iris.Handler`，第二个是`CheckJWT(iris.Context) bool`。

```go
import (
    // [...]
    "github.com/iris-contrib/middleware/jwt"
)

// [...]

j := jwt.New(jwt.Config{
    // Extract by the "token" url.
    Extractor: jwt.FromParameter("token"),

    ValidationKeyGetter: func(token *jwt.Token) (interface{}, error) {
	return []byte("My Secret"), nil
    },
    SigningMethod: jwt.SigningMethodHS256,
})
```

**3.** 要在websocket升级过程之前注册它，你只需将jwt `j`中间件放到已注册的websocket端点路由中，在`websocket.Handler(websocketServer)`之前。

```go
import (
    "github.com/kataras/iris/v12"
    "github.com/kataras/iris/v12/websocket"
    "github.com/kataras/neffos"

    "github.com/iris-contrib/middleware/jwt"
)

func main(){
    app := iris.New()
    // [websocketServer := neffos.New....]
    app.Get("/echo", j.Serve, websocket.Handler(websocketServer))
    app.Run(iris.Addr(":8080"))
}
```

**3.1.** 要在一个事件上注册，你可以使用jwt中间件的`CheckJWT(iris.Context)error`方法，并将任何错误返回到事件的回调。

```go
// [websocketServer := neffos.New....]
websocketServer.OnConnect = func(c *neffos.Conn) error {
    ctx := websocket.GetContext(c)
    if err := j.CheckJWT(ctx); err != nil {
        // will send the above error on the client
        // and will not allow it to connect
        // to the websocket server at all.
        return err
    }

    log.Printf("[%s] connected to the server", c.ID())
    return nil
}
```

**4.** 要在websocket事件回调中获得claims/the payload：

- 当你能够访问jwt中间件时，你可以直接使用它的`Get`方法。

```go
ctx := websocket.GetContext(...)
user :=  j.Get(ctx)
```

- 否则使用`ctx.Values().Get("jwt")`，这是`*jwt.Token`值在认证请求中被存储的关键。

```go
func (nsConn *neffos.NSConn, msg neffos.Message) error {
    ctx := websocket.GetContext(nsConn.Conn)
    user := ctx.Values().Get("jwt").(*jwt.Token)

    log.Printf("This is an authenticated request\n")
    log.Printf("Claim content:")
    log.Printf("%#+v\n", user.Claims)
    // [...]
}
```

**5.** 而客户端，在这种情况下是浏览器，可能看起来像这样。

```js
var token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIx"+
"MjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0Ijoz"+
"MjEzMjF9.8waEX7-vPKACa-Soi1pQvW3Rl8QY-SUFcHKTLZI4mvU";

var wsURL = "ws://localhost:8080/echo?token=" + token;
// [...]
try {
    var conn = await neffos.dial(wsURL, { namespace: events...});
} catch(err) {
    // [handle unauthenticated error...]
}
```

> 当然，在生产中，你的服务器端必须包含路由，他们的工作将是为你的每个用户创建令牌，然后客户端必须存储它，并在每次向服务器请求时作为HTTP Header发送，默认的jwt提取令牌值的行为是通过`Authentication： Bearer $TOKEN "头。
