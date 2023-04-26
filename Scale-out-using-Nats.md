本节解释了为扩展而设置NATS服务器的各个方面。

## 设置

1. 从<https://nats-io.github.io/docs/nats_server/installation.html>下载并运行Nats。
2. 在Go的导入语句中添加`github.com/kataras/neffos/stackexchange/nats`并使用它。

## 使用

第一个也是唯一需要的输入参数是nats服务器的URL连接字符串。服务器地址用逗号`,`分开。如果它是空的，则默认为 "nats:/127.0.0.1:4222"。

第二个是可选的，可以用来注册各种nats客户端选项，比如认证，见[available nats.go options](https://github.com/nats-io/nats.go/blob/6eb6122d3827c87e99b9a095ef3667d5aedf3b37/nats.go#L545-L875)。

nats StackExchange的客户端配置默认为【nats.go DefaultOptions】(https://github.com/nats-io/nats.go/blob/6eb6122d3827c87e99b9a095ef3667d5aedf3b37/nats.go#L120-L129)。

```go
import "github.com/kataras/neffos/stackexchange/nats"

// [server := neffos.New...]

exc, err := nats.NewStackExchange(":4222")
if err != nil {
	// [...]
}
server.UseStackExchange(exc)
```

如果你在多个neffos应用程序中使用同一个nats服务器实例，请将其`exc.SubjectPrefix`设置为不同的值。

## 引用

* [What is Nats](https://nats-io.github.io/docs/developer/concepts/intro.html)
* [Nats Server Configuration](https://nats-io.github.io/docs/nats_server/configuration.html)
