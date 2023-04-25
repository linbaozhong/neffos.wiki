使用neffos，你可以发送任何类型的数据，记得吗？`neffos.Message.Body`字段只是一个`[]byte`。简而言之，`neffos.Message.Body`是客户端/服务器发送的原始数据，neffos包的用户可以使用任何格式在读取时解密，并在发送时解密，如`protocol-buffers`、`encoding/json`、`encoding/xml`等。

在这一节中，你将学习如何使用`neffos.Marshal'的`Emit'发送`JSON'数据，以及如何使用`neffos.Message.Unmarshal'方法读取事件回调中的这些数据。如果你想发送/读取的值没有完成发送时的`neffos.MessageObjectMarshaler'和读取时的`neffos.MessageObjectUnmarshaler'，`neffos.DefaultMarshaler/Unnmarshaler'将被用于`neffos.Marshal'和`neffos.Message.Unmarshal'，因此neffos对结构值使用的默认编码是JSON。下面你将看到上述内容的简要概述：

```go
package neffos

var (
    DefaultMarshaler = json.Marshal
    DefaultUnmarshaler = json.Unmarshal
)

type (
    MessageObjectMarshaler interface {
        Marshal() ([]byte, error)
    }

    MessageObjectUnmarshaler interface {
        Unmarshal(body []byte) error
    }
)

type Message struct {
    // [...]
}

func (m *Message) Unmarshal(outPtr interface{}) error {
    if unmarshaler, ok := outPtr.(MessageObjectUnmarshaler); ok {
        return unmarshaler.Unmarshal(m.Body)
    }

    return DefaultUnmarshaler(m.Body, outPtr)
}
```

## Create our userMessage structure

```go
// file: main.go

// userMessage实现了 `neffos.MessageBodyMarshaler` `neffos.MessageBodyUnmarshaler`.
type userMessage struct {
    From string `json:"from"`
    Text string `json:"text"`
}

//默认为`DefaultUnmarshaler & DefaultMarshaler`，如果实例的Marshal和Unmarshal方法缺失，就会调用json.Unmarshal和json.Marshal，然而对于这个例子，我们也完成了MessageBodyMarshaler和MessageBodyUnmarshaler，这些可以帮助你定制输出和输入格式。
func (u *userMessage) Marshal() ([]byte, error) {
    return json.Marshal(u)
}

func (u *userMessage) Unmarshal(b []byte) error {
    return json.Unmarshal(b, u)
}
```

## Define the server and client events

```go
// file: main.go

var serverAndClientEvents = neffos.Namespaces{
    namespace: neffos.Events{
        neffos.OnNamespaceConnected: func(c *neffos.NSConn, msg neffos.Message) error {
            log.Printf("[%s] connected to namespace [%s].", c, msg.Namespace)
            return nil
        },
        neffos.OnNamespaceDisconnect: func(c *neffos.NSConn, msg neffos.Message) error {
            log.Printf("[%s] disconnected from namespace [%s].", c, msg.Namespace)
            return nil
        },

        neffos.OnRoomJoined: func(c *neffos.NSConn, msg neffos.Message) error {
            text := fmt.Sprintf("[%s] joined to room [%s].", c, msg.Room)
            log.Printf("\n%s", text)

            // notify others.
            if !c.Conn.IsClient() {
                c.Conn.Server().Broadcast(c, neffos.Message{
                    Namespace: msg.Namespace,
                    Room:      msg.Room,
                    Event:     "notify",
                    Body:      []byte(text),
                })
            }

            return nil
        },
        neffos.OnRoomLeft: func(c *neffos.NSConn, msg neffos.Message) error {
            text := fmt.Sprintf("[%s] left from room [%s].", c, msg.Room)
            log.Printf("\n%s", text)

            // notify others.
            if !c.Conn.IsClient() {
                c.Conn.Server().Broadcast(c, neffos.Message{
                    Namespace: msg.Namespace,
                    Room:      msg.Room,
                    Event:     "notify",
                    Body:      []byte(text),
                })
            }

            return nil
        },

        "chat": func(c *neffos.NSConn, msg neffos.Message) error {
            if !c.Conn.IsClient() {
                c.Conn.Server().Broadcast(c, msg)
            } else {
                var userMsg userMessage
                err := msg.Unmarshal(&userMsg)
                if err != nil {
                    log.Fatal(err)
                }
                fmt.Printf("%s >> [%s] says: %s\n", msg.Room, userMsg.From, userMsg.Text)
            }
            return nil
        },
        // client-side only event to catch any server messages comes from the custom "notify" event.
        "notify": func(c *neffos.NSConn, msg neffos.Message) error {
            if !c.Conn.IsClient() {
                return nil
            }

            fmt.Println(string(msg.Body))
            return nil
        },
    },
}
```

## Create and run our Server

```go
// file: main.go

func startServer() {
    server := neffos.New(gobwas.DefaultUpgrader, serverAndClientEvents)
    server.IDGenerator = func(w http.ResponseWriter, r *http.Request) string {
        if userID := r.Header.Get("X-Username"); userID != "" {
            return userID
        }

        return neffos.DefaultIDGenerator(w, r)
    }

    server.OnUpgradeError = func(err error) {
        log.Printf("ERROR: %v", err)
    }

    server.OnConnect = func(c *neffos.Conn) error {
        if c.WasReconnected() {
            log.Printf("[%s] connection is a result of a client-side re-connection, with tries: %d", c.ID(), c.ReconnectTries)
        }

        log.Printf("[%s] connected to the server.", c)

        // if returns non-nil error then it refuses the client to connect to the server.
        return nil
    }

    server.OnDisconnect = func(c *neffos.Conn) {
        log.Printf("[%s] disconnected from the server.", c)
    }

    log.Printf("Listening on: %s\nPress CTRL/CMD+C to interrupt.", addr)
    http.Handle("/", http.FileServer(http.Dir("./browser")))
    http.Handle(endpoint, server)
    log.Fatal(http.ListenAndServe(addr, nil))
}
```

## Create our (Go) Client side

```go
// file: main.go

func startClient() {
    scanner := bufio.NewScanner(os.Stdin)

    fmt.Print("Please specify a username: ")
    if !scanner.Scan() {
        return
    }
    username := scanner.Text()

    // 通过拨打服务器启动websocket连接。
    client, err := neffos.Dial(
        // Optional context cancelation and deadline for dialing.
        nil,
        // The underline dialer, can be also a gobwas.Dialer/DefautlDialer or a gorilla.Dialer/DefaultDialer.
        // Here we wrap a custom gobwas dialer in order to send the username among, on the handshake state,
        // see `startServer().server.IDGenerator`.
        gobwas.Dialer(gobwas.Options{Header: gobwas.Header{"X-Username": []string{username}}}),
        // The endpoint, i.e ws://localhost:8080/path.
        addr+endpoint,
        // The namespaces and events, can be optionally shared with the server's.
        serverAndClientEvents)

    if err != nil {
        log.Fatal(err)
    }

    defer client.Close()

    go func() {
        <-client.NotifyClose
        os.Exit(0)
    }()

    // connect to the "default" namespace.
    c, err := client.Connect(nil, namespace)
    if err != nil {
        log.Fatal(err)
    }
    askRoom:
    fmt.Print("Please specify a room to join, i.e room1: ")
    if !scanner.Scan() {
        log.Fatal(scanner.Err())
    }
    roomToJoin := scanner.Text()

    room, err := c.JoinRoom(nil, roomToJoin)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Fprint(os.Stdout, ">> ")

    for {
        if !scanner.Scan() {
            log.Printf("ERROR: %v", scanner.Err())
            break
        }

        text := scanner.Text()

        if text == "exit" {
            break
        }

        if text == "leave" {
            room.Leave(nil)
            goto askRoom
        }

        // 用户名是连接的ID ==
        // room.String() 返回 -> NSConn.String() 返回 -> Conn.String() 返回 -> Conn.ID()
        //由服务器端通过`Server#IDGenerator`生成的。
        userMsg := userMessage{From: username, Text: text}
        room.Emit("chat", neffos.Marshal(userMsg))

        fmt.Fprint(os.Stdout, ">> ")
    }
}
```

## Create our (Javascript browserify) Client side

在这个例子中，我们做了一个例外，我们也包括了浏览器端，所以你可以小试身手。

阅读更多关于 [neffos.js](https://github.com/kataras/neffos.js).

```js
// file: browser/app.js

const neffos = require('neffos.js');

var scheme = document.location.protocol == "https:" ? "wss" : "ws";
var port = document.location.port ? ":" + document.location.port : "";
var wsURL = scheme + "://" + document.location.hostname + port + "/echo";

var outputTxt = document.getElementById("output");

function addMessage(msg) {
    outputTxt.innerHTML += msg + "\n";
}

function handleError(reason) {
    console.log(reason);
    window.alert(reason);
}

class UserMessage {
    constructor(from, text) {
        this.from = from;
        this.text = text;
    }
}


async function handleNamespaceConnectedConn(nsConn) {
    const roomToJoin = prompt("Please specify a room to join, i.e room1: ");
    nsConn.joinRoom(roomToJoin);

    let inputTxt = document.getElementById("input");
    let sendBtn = document.getElementById("sendBtn");

    sendBtn.disabled = false;
    sendBtn.onclick = function () {
        const input = inputTxt.value;
        inputTxt.value = "";

        switch (input) {
            case "leave":
                nsConn.room(roomToJoin).leave();
                // or room.leave(); 
                break;
            default:
                const userMsg = new UserMessage(nsConn.conn.ID, input);
                nsConn.emit("chat", neffos.marshal(userMsg));
                addMessage("Me: " + input);
        }
    };
}

async function runExample() {
    // You can omit the "default" and simply define only Events, the namespace will be an empty string"",
    // however if you decide to make any changes on this example make sure the changes are reflecting inside the ../server.go file as well.
    try {
        const username = prompt("Please specify a username: ");

        const conn = await neffos.dial(wsURL, {
            default: { // "default" namespace.
                _OnNamespaceConnected: function (nsConn, msg) {
                    addMessage("connected to namespace: " + msg.Namespace);
                    handleNamespaceConnectedConn(nsConn);
                },
                _OnNamespaceDisconnect: function (nsConn, msg) {
                    addMessage("disconnected from namespace: " + msg.Namespace);
                },
                _OnRoomJoined: function (nsConn, msg) {
                    addMessage("joined to room: " + msg.Room);
                },
                _OnRoomLeft: function (nsConn, msg) {
                    addMessage("left from room: " + msg.Room);
                },
                notify: function (nsConn, msg) {
                    addMessage(msg.Body);
                },
                chat: function (nsConn, msg) { // "chat" event.
                    const userMsg = msg.unmarshal()
                    addMessage(userMsg.from + ": " + userMsg.text);
                }
            }
        }, {
            headers: {
                'X-Username': username
            },
            // if > 0 then on network failures it tries to reconnect every 5 seconds, defaults to 0 (disabled).
            reconnect: 5000
        });

        conn.connect("default");

    } catch (err) {
        handleError(err);
    }
}

runExample();
```

## Third-party Requirements

- [NPM](https://nodejs.org)

## How to run

打开一个终端窗口实例并执行：

```sh
$ cd ./browser
# build the browser-side client: ./browser/bundle.js which ./browser/index.html imports.
$ npm install && npm run-script build 
$ cd ../
$ go run main.go server # start the neffos websocket server.
```

打开一些网络浏览器窗口并导航到<http://localhost:8080>、
每个窗口都会要求输入用户名和要加入的房间，每个窗口（客户端连接）和服务器都会收到命名空间连接/断开连接、房间加入/离开和聊天事件的通知。

要启动go客户端，只需打开一个新的终端窗口并执行：
```sh
$ go run main.go client
```

它也会要求你提供用户名和要加入的房间，它的行为与`./browser/app.js`浏览器端应用程序完全一样。

通过浏览资源库的[_examples/basic](https://github.com/kataras/neffos/tree/master/_examples/basic)目录来阅读这个例子的完整源代码。

你可以继续学习如何发送和接收[[Protobufs]]。
