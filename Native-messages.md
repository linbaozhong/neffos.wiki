当应用程序期望只接受和发送原始/原生websocket消息时，neffos的几乎所有功能都被禁用，因为没有任何自定义消息格式可以通过 "ack "步骤。

当只允许原生消息是一个事实？
* 当注册的命名空间只有一个，而且是空的，只包含一个注册的事件，即 "OnNativeMessage"。
  * 当`Events{...}`被使用而不是`Namespaces{ "namespaceName"： Events{...}}，那么命名空间就是空的""。

如果应用程序希望一些客户使用neffos，而另一些客户使用浏览器和软件库提供的原生websocket API，那么原生消息事件可以与任何其他事件并列使用。然而，除非真的有必要，否则不建议启用该功能，你使用neffos是为了其功能和性能，否则何必呢？

让我们首先创建一个简单的websocket客户端，只使用浏览器的websocket API。

```html
<html>

<body style="padding:10px;">
    <input type="text" id="messageTxt" />
    <button type="button" id="sendBtn">Send</button>
    <div id="messages" style="width: 375px;margin:10 0 0 0px;border-top: 1px solid black;">
    </div>

    <script type="text/javascript">
        var messageTxt = document.getElementById("messageTxt");
        var messages = document.getElementById("messages");
        var sendBtn = document.getElementById("sendBtn")

        // You see? No neffos at all here.
        w = new WebSocket("ws://localhost:8080/endpoint");
        w.onopen = function () {
            console.log("Websocket connection enstablished");
        };
        w.onclose = function () {
            appendMessage("<div><center><h3>Disconnected</h3></center></div>");
        };
        w.onmessage = function (message) {
            appendMessage("<div>" + message.data + "</div>");
        };

        sendBtn.onclick = function () {
            myText = messageTxt.value;
            messageTxt.value = "";

            appendMessage("<div style='color: red'> me: " + myText + "</div>");
            w.send(myText);
        };

        messageTxt.addEventListener("keyup", function (e) {
            if (e.keyCode === 13) {
                e.preventDefault();

                sendBtn.click();
            }
        });

        function appendMessage(messageDivHTML) {
            messages.insertAdjacentHTML('afterbegin', messageDivHTML);
        }
    </script>
</body>

</html>
```

**启用原生消息功能**是通过定义一个`neffos.OnNativeMessage'内置事件来完成的。

```go
var pongMessage = []byte("pong")

var events = neffos.Events{
    neffos.OnNativeMessage: func(c *neffos.NSConn, msg neffos.Message) error {
        // ^^^^^^^^^^^^^^^
        log.Printf("Got: %s", string(msg.Body))

        if !c.Conn.IsClient() {
            return c.Conn.Socket().WriteText(pongMessage, 0)
            //                     ^^^^^^^^^
        }

        return nil
    },
}
```

现在让我们做一个neffos服务器，它可以接受并发送至上述的客户端。

```go
func runServer() {
    websocketServer := neffos.New(gorilla.DefaultUpgrader, events)

    router := http.NewServeMux()
    router.Handle("/endpoint", websocketServer)
    router.Handle("/", http.FileServer(http.Dir("./browser")))

    log.Println("Serving websockets on localhost:8080/endpoint")
    log.Fatal(http.ListenAndServe(":8080", router))
}
```

也可以使用任何第三方websocket库或标准的`net/x/websocket`来创建go-client端，但在这种情况下，我们将创建一个neffos端：

```go
func runClient() {
    ctx := context.Background()

    client, err := neffos.Dial(ctx,
        gorilla.DefaultDialer,
        "ws://localhost:8080/endpoint",
        events)

    if err != nil {
        panic(err)
    }

    // Connect does nothing at this case,
    // it just returns a connection to work with its methods.
    c, err := client.Connect(ctx, "")
    if err != nil {
        panic(err)
    }

    c.Conn.Socket().WriteText([]byte("ping"), 0)

    <-client.NotifyClose
}
```

上述例子的完整源代码可在[_examples/native-messages](https://github.com/kataras/neffos/_examples/native-messages)获得。