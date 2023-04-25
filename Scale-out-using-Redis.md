本节解释了为扩展而设置Redis服务器的各个方面。

## 设置

1. 从<https://redis.io/download>下载并运行Redis。
   *或对于Windows操作系统，<https://github.com/ServiceStack/redis-windows>
2. 在Go的导入语句中添加`github.com/kataras/neffos/stackexchange/redis`并使用它。

## 使用

第一个输入参数是可选的redis客户端配置。

第二个参数是redis的**channel 前缀**，消息将被发布，连接将被订阅。

设置一个channel 前缀可以将一个neffos应用程序与其他使用不同channel 前缀的应用程序隔离。

```go
import "github.com/kataras/neffos/stackexchange/redis"

// [server := neffos.New...]

exc, err := redis.NewStackExchange(redis.Config{}, "MyChatApp")
if err != nil {
	// [...]
}
server.UseStackExchange(exc)
```

## 根据需要配置选项

选项可以在`Config`结构中设置。

| Name   |      Description      |  Default |
|----------|:-------------|------:|
| Network |  Protocol to use | "tcp" |
| Addr | Network address of a single redis instance |  "127.0.0.1:6379" |
| Clusters | A list of network addresses for redis clusters | nil |
| Password | A password to connect | empty |
| DialTimeout | Max time to connect | 0 |
| MaxActive | Keep open at least the given number of connections to the redis instance | 10 |

## Redis集群

Redis集群是一种通过使用多个Redis服务器实现高可用性的方法。集群由 "Clusters []string "配置字段支持。

## 参考文献

* [What is Redis Clustering](https://redis.io/topics/cluster-spec)
* [Redis documentation](https://redis.io)