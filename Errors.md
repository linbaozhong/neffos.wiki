
Neffos在其发送和接收过程中，将主体和错误分开。当Emit或Reply时，对方的`neffos.Message.Body`被填充了所提供的数据，但如果事件回调返回一个非零的错误，那么传入的`neffos.Message.Err`被设置为标准的go`error`，填充了远程的错误文本。然而，根据应用程序的要求，你可能想指定并赋予这些错误更多的意义，即能够像对待`io.Reader'可能返回的`io.EOF'那样，将它们与本地事件进行比较。

为了**在同一个应用程序中**支持有意义的错误，需要比较本地错误和远程错误的每一方都必须通过包级的`RegisterKnownError(err error)`函数将它们标记为 "已知 "错误。所有已知的错误将与传入的错误文本进行比较，如果匹配，那么这个错误将被设置为`neffos.Message.Err`字段，因此调用者可以直接比较`knwonError == msg.Err`。对于动态错误（即它的`Error() string`可以根据运行时的条件而不同），`RegisterKnownError`处理一个特殊情况的错误包含一个`ResolveError(errorText string) bool`方法。

给出下面的例子：

```go
// myapp/shared/errors.go
import "errors"
import "github.com/kataras/neffos"

var MyError = errors.New("my error")

func init() {
    // Now the 'MyError' can be compared against
    // a server or client side's incoming Message.Err field.
    neffos.RegisterKnownError(MyError)
}
```

```go
// myapp/server/server.go
import "myapp/shared"
import "github.com/kataras/neffos"

func onSomething(c *neffos.NSConn, msg neffos.Message) error {
    if somethingBad {
        // send the MyError as a response
        // of this namespace's event to the client side.
        return shared.MyError
    }

    // [...]
    return nil
}
```

```go
// myapp/client/client.go
import "myapp/shared"
import "github.com/kataras/neffos"

func onSomething(c *neffos.NSConn, msg neffos.Message) error {
    if msg.Err != nil {
        if msg.Err == shared.MyError {
            // [handle MyError coming from server to client...]
        }

        // [handle other error...]
    }


    // [...]
    return nil
}
```

Read the [[Wait for response|The-ask-method]] section for a more comprehensive usage of that kind of errors.

Continue by reading about [[Namespaces]].