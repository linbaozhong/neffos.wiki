我们不要在这里浪费时间，如果你已经读过了[[Encoding]]部分，我们可以马上开始。

## 安装protocol buffers

通过下载github发布的 protocol-buffers生成器并将其添加到你的$PATH环境变量中来安装，你可以在[这个github页面](https://github.com/protocolbuffers/protobuf/releases/)找到发布的 protocol-buffers。

关于Go的protocol-buffers的细节可以在[evelopers.google.com/protocol-buffers/docs/gotutorial](https://developers.google.com/protocol-buffers/docs/gotutorial)找到。

##用protobuf定义数据结构

我们先来定义一下结构的样子。

在你的包上创建一个名为`user_message.proto`的新文件，并将其填充。

```go
syntax="proto3";

package main;

message UserMessage {
    string Username =1;
    string Text = 2;
}
```

## Generate proto for Go

Protobufs需要生成代码。

启动一个会话终端并执行：

```sh
$ protoc --go_out=. user_message.proto
```

这将创建一个`user_message.pb.go`，它以protobuf形式扩展了Go的数据结构。

## Javascript support

* https://github.com/protocolbuffers/protobuf/tree/master/js#commonjs-imports
* https://github.com/protobufjs/protobuf.js#nodejs (with browserify)
    * We use that in [_examples/protobuf/browser](https://github.com/kataras/neffos/tree/master/_examples/protobuf/browser) repository example.
* https://github.com/protobufjs/protobuf.js#browsers (alternative)

## Proto Marshal and Unmarshal 

```go
userMsg := &UserMessage{
    Username: "my username",
    Text: "text from terminal",
}

// send data to the "chat" event.
body, err := proto.Marshal(userMsg)
if err != nil {
    // [handle err...]
}
c.EmitBinary("chat", body)
```

```go
// assuming that we are on the other side's "chat" event's callback,
// here is how you can read protobuf data.
var userMsg UserMessage
if err := proto.Unmarshal(msg.Body, &userMsg); err != nil {
    return err
}

// userMsg.Username == "my username"
// userMsg.Text == "text from terminal"
```

通过导航到资源库的[_examples/protobuf](https://github.com/kataras/neffos/tree/master/_examples/protobuf)目录来阅读完整的源代码。