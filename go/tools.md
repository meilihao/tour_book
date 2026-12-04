# tools
- [查看pkg, 比如badger被谁使用了](https://pkg.go.dev/github.com/dgraph-io/badger?tab=importedby)

## 重构
- gofmt

	- `gofmt -r '"log" -> "github.com/rs/zerolog/log"' -l .`: 基于纯字符串替换的替换package, 建议用gorename
- gorename: 安全的标识符替换, 会保证替换前后Go语法的正确性
- gomvpkg:移动包并更新包导入路径

## 性能
- [pyroscope](https://colobu.com/2022/01/27/pyroscope-a-continuous-profiling-platform/)
- [benchstat]()

	go官方性能基准比较工具, 取代原有的benchcmp

## format
- [go-humanize, 将时间、数字和存储大小格式化为友好可读的格式](https://github.com/dustin/go-humanize)

## db
- [在 Golang 利用 golang-migrate 實現 database migration](https://bingdoal.github.io/backend/2022/04/golang-golang-migrate-db-migration/)

## Json
- [ffjson # faster JSON serialization for Go](https://github.com/pquerna/ffjson)
- [json-iterator/go](https://github.com/json-iterator/go)

## others
- [csv解析](https://github.com/gocarina/gocsv)
- [skip utf8 bom](https://github.com/dimchansky/utfbom)
- [test](https://github.com/stretchr/testify)
- pdf

	- [github.com/johnfercher/maroto](https://github.com/johnfercher/maroto)

		问题:
		1. 中文自动换行位置显示出现"-"

			中文换行: `BreakLineStrategy: breakline.DashStrategy`
			内容与边线重合: 用内边距
		2. 表格线粗细不一致, 比如全局rowStyles=`BorderType:      border.Full`时

		> reportlab(python)支持内容是html, 长文本可用其他组件包裹来实现自动换行; 支持生成图表
	- [github.com/unidoc/unipdf](https://github.com/unidoc/unipdf)

		需要license
- template

	- [fasttemplate](https://github.com/valyala/fasttemplate)
- config

	推荐: spf13/viper

    - yaml

		- [config](https://github.com/uber-go/config)

			多源合并 = 支持覆盖效果, 类似ini
- 阅读源码

	- [**GoAnalysis**](https://mp.weixin.qq.com/s/IhAR0JJ2mC6gnzoi-gLxBw)

		- [可视化阅读Kubelet（一）：从宏观架构到启动全流程](https://mp.weixin.qq.com/s/IhAR0JJ2mC6gnzoi-gLxBw)
- ui

	- Wails: [WEB跨平台桌面程序构建工具对比（Electron、Tauri、Wails）](https://juejin.cn/post/7164243328190382093)
	
		- [Why Golang instead of Rust to develop the Krater desktop app](https://blog.moonguard.dev/why-golang-instead-of-rust-to-develop-the-krater-desktop-app)
		- [web-to-desktop-framework-comparison](https://github.com/Elanis/web-to-desktop-framework-comparison)
	- [Go 跨平台 UI 框架 wails mygo nsgo 横向对比](https://mp.weixin.qq.com/s/DU1_OKcV9LAGRHCgb7UyoA)
- 任务队列

	- [Asynq简单、可靠、高效的分布式任务队列](https://juejin.cn/post/7184406673879449658)
- Go Interpreter(解析器)

	- [Yaegi](https://github.com/traefik/yaegi)
	- [Gengine]()
- terminal
	
	- [tuios](https://github.com/Gaurav-Gosain/tuios)
	- [Go 终端 UI 神器 Bubble Tea：打造优雅命令行应用的终极框架](https://mp.weixin.qq.com/s/ZSGVu2xkeLlPzer58uWwGA)
- git

	- [ArtifactFS：Cloudflare 用 Go 写了个 FUSE 文件系统，Git 大仓库秒挂载](https://mp.weixin.qq.com/s/2S84p85rupg3FUqYLYGJEg)

		- FUSE 驱动：用 jacobsa/fuse 实现用户态文件系统
- glob
	[gobwas/glob]()

		gobwas/glob 是 Go 生态里最快的 glob 模式匹配库。支持完整的 shell 风格通配符，包括 ** 超级通配、 {a,b} 花括号、 [a-z] 字符范围

## http client
- [github.com/go-resty/resty/v2](https://github.com/go-resty/resty)

	**SetBody()后resty可能修改body内容 by fmtBodyString()**, 实现AWS4-HMAC-SHA256时遇到
- [github.com/guonaihong/gout](https://github.com/guonaihong/gout)

	debug打印的内容可能与实际返回的类型不一致, 小概率遇到(json number变integer)

## error
- [errgroup]()

## print struct
- [github.com/davecgh/go-spew， **推荐**](github.com/davecgh/go-spew)

	```go
	package main

	import (
	    "github.com/davecgh/go-spew/spew"
	)

	type Project struct {
	    Id      int64  `json:"project_id"`
	    Title   string `json:"title"`
	    Name    string `json:"name"`
	    Data    string `json:"data"`
	    Commits string `json:"commits"`
	}

	func main() {
	    o := Project{Name: "hello", Title: "world"}
	    spew.Dump(o)
	}
	```
- [Go数据结构完美打印](https://github.com/shivamMg/ppds)

## memmap 可视化数据结构工具
```go
package main

import (
	"bytes"
	"io/ioutil"

	"github.com/bradleyjkemp/memviz"
)

func main() {
	type T struct {
		Id     int
		Name   string
		Parent *T
	}

	var t, tP T

	tP.Id = 0
	tP.Name = "0"

	t.Id = 1
	t.Name = "1"
	t.Parent = &tP

	buf := &bytes.Buffer{}
	memviz.Map(buf, &t)
	ioutil.WriteFile("a.dot", buf.Bytes(), 0600)
}
```

生成图片:
```
dot -Tpng -o a.png a.dot
```

### gpt
- [github.com/diskfs/go-diskfs](https://github.com/diskfs/go-diskfs)
- [github.com/rekby/gpt](https://github.com/rekby/gpt)

## 压缩binary
- [使用 upx 压缩 go build 打包的可执行文件](https://abelsu7.top/2019/10/24/go-build-compress-using-upx/)

## 代码混淆
- [go代码混淆 - gobfuscate](https://www.bcskill.com/index.php/archives/1000.html)
- [Go 隐身术：用 Garble 混淆你的代码](https://github.com/burrowers/garble)
- [gostringungarbler: 自动解密garble 混淆字串](https://github.com/mandiant/gostringungarbler)

## 调优
- [Go调优神器trace介绍](https://studygolang.com/articles/9693)
- [goleak : 一个可以事前检测 Go 泄漏的工具](https://mp.weixin.qq.com/s?__biz=MzUzNTY5MzU2MA==&mid=2247494572&idx=1&sn=f6281cd182e7bfb7f20cd3641cb93306)
https://pkg.go.dev/github.com/dgraph-io/badger?tab=importedby
## script
- [在 Linux 中使用 Go 作为脚本语言](https://studygolang.com/articles/12461)

    ```bash
    # go get github.com/erning/gorun
    # echo ':golang:E::go::/usr/local/bin/gorun:OC' | sudo tee /proc/sys/fs/binfmt_misc/register
    # echo '-1' |sudo tee /proc/sys/fs/binfmt_misc/golang # [删除golang](https://android.googlesource.com/kernel/x86_64/+/android-5.0.0_r0.12/Documentation/binfmt_misc.txt)
    ```
- [github.com/bitfield/script](https://github.com/bitfield/script)

## crypto
- [go-dongle](github.com/golang-module/dongle)
- [go-cryptobin](https://github.com/deatil/go-cryptobin)

## encoding
### xlsx
- [github.com/xuri/excelize/v2](https://github.com/qax-os/excelize)

	- 当且仅有一个sheet时, 其无法删除
### pdf
- [github.com/johnfercher/maroto](https://github.com/johnfercher/maroto)

unipdf提取文字有水印干扰, 建议用github.com/ledongthuc/pdf

## 调试
### 符号
- `go tool nm ./build/xxx-core | grep Version`

## cgo
### 调用so
- https://kgithub.com/ebitengine/purego

	推荐: 使用RTLD_LAZY, 否则明明符号存在还会报"undefined symbol"

	input:
	- char sParam[2000] = {0}; FV_GetDevParam(sParam) => var FV_GetDevParam func([]byte) int64

## dev
- [Motty 是一个桌面 SSH 客户端](https://github.com/t8y2/motty/blob/main/README.zh-CN.md)
- [Arc 风格的 Markdown 编辑器](https://github.com/Ciao1019/ArcMD)

### FAQ
#### vscode 智能提示突然消失
vscode的go插件启用了gopls, 但gopls总是崩溃.

解决方法, 关闭gopls:
```
"go.useLanguageServer": false
```

#### vscode 插件Go 安装工具
通过`ctrl+shift+p`打开面板, 输入`go:install/Update Tools`，回车后，选择所有插件(勾一下全选)，点击确认，进行安装即可

配置说明:
```json
"go.autocompleteUnimportedPackages": true, // 自动完成未导入的包
"go.inferGopath": true, // 如果遇到使用标准包可以出现代码提示，但是使用自己的包或者第三方库无法出现代码提示，可以查看一下该配置项
"http.proxy": "https://192.168.0.233:3142", // VSCode 的一些插件需要配置代理，才能够正常安装
//  "http.proxy": "192.168.0.233:3142",
"http.proxyStrictSSL": false,
"go.docsTool": "gogetdoc", // 如果引用的包使用了 ( . "aa.com/text") 那这个text包下的函数也无法跳转进去, 可将 "go.docsTool" 改为 gogetdoc，默认是 godoc
```

#### [vscode go依赖更新](https://github.com/golang/vscode-go/blob/master/docs/commands.md#go-installupdate-tools)
打开golang 项目, 右键选择`Go: Show All Commands...`(或Ctrl+Shift+P) -> 输入`Go: Install/Update Tools`, 在下拉中选中该命令 -> 选择全部插件, 点击输入框右侧的"ok"按钮即可.

#### VSCode 运行go test显示打印日志 & 不使用test cache
`文件->首选项->设置->工作区设置->在setting.json中编辑`, 在settings节点下添加`"go.testFlags": ["-v", "-count=1"]`, 保存即可

> [`"go.testFlags": ["-v"]`](https://github.com/Microsoft/vscode-go/issues/1377)

### 粘包
- [FixedHeaderReceiveFilter](https://github.com/zboyco/go-server/blob/master/socket.go)

	实现bufio.SplitFunc

	go内置了4个splitFunc,当然也支持自定义:

	type SplitFunc func(data []byte, atEOF bool) (advance int, token []byte, err error)
	splitFUnc的功能就是:根据两个参数返回下一次Scan需要前进几个字节(advance)，分割出来的数据(token)，以及错误(err)
	参数:
		-- data(字节切片): 	 缓冲区的有效数据
		-- atEOF(bool):		是否已经输入完成(scanner是否扫描到源的结尾了),若没有则duplicate扩容!
	返回值:
		-- advance(int):	Scan需要前进几个字节(advance)
		-- token(字节切片):	 分割出来的数据
		-- err(error):		错误

### 交互式
#### 命令
- [交互式命令](https://typonotes.com/books/golang/cobra-in-action/03-interactive-command/)

	使用 https://github.com/spf13/cobra 实现命令工具
	使用 https://github.com/go-survey/survey 实现交互式命令
#### shell
[ishell:创建交互式cli应用程序库](https://studygolang.com/articles/18019)

	by [abiosoft/ishell](https://github.com/abiosoft/ishell)

