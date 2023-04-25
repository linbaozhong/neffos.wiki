Neffos是一个跨平台的软件包。

唯一的要求是[Go编程语言](https://golang.org/dl)，版本1.13及以上。

```bash
$ go get github.com/kataras/neffos@latest
```

或者在你的`go.mod`文件中：

```bash
module your_project_name

go 1.13

require (
    github.com/kataras/neffos v0.0.14
)
```

## 故障排除

如果你在安装过程中得到一个网络错误，请确保你设置了一个有效的[GOPROXY环境变量](https://github.com/golang/go/wiki/Modules#are-there-always-on-module-repositories-and-enterprise-proxies)。

```sh
go env -w GOPROXY=https://goproxy.cn,https://gocenter.io,https://goproxy.io,direct
```

## 如何更新

这里有一个go-get命令，可以获得最新、最棒的neffos版本。Master分支通常足够稳定。

```bash
$ go get github.com/kataras/neffos@master
```

继续阅读我们的[[Getting Started]] 教程。
