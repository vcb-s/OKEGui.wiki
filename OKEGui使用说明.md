## 目录
1. 安装
2. 需要文件准备
3. 载入任务
4. 运行任务
5. 常见错误检查

## 安装

1. OKEGui需要.net 4.5。Windows 8/Windows Server 2012及以上自带；Windows 7和Windows Server 2008需要自行安装:https://www.microsoft.com/zh-cn/download/details.aspx?id=30653

2. OKEGui自带的qaac工具依赖Apple Quicktime. 这点请确保你的机器按照压制组需要正确安装了iTunes或者QT Lite: https://www.free-codecs.com/qt_lite_download.htm

3. 下载最新Release的zip压缩包，解压到一个纯英文目录下。双击其中OKEGui.exe，如果能正确运行显示出窗口，即安装成功。

## 需要文件准备

OKEGui每一批任务需要准备3个文件。这三个文件需要放在同一个文件夹内，通常建议放在蓝光的BDMV目录下。

### 编码器文件
编码器文件一般为x265.exe/x265_10b.exe，名称随意。目前OKEGui只支持x265编码。

### vpy脚本文件
vpy脚本文件指定了预处理方式。OKEGui要求vpy文件中含有两个固定的tag：

`#OKE:INPUTFILE`\
`a = "00000.m2ts"`


`#OKE:DEBUG`\
`Debug = True`\
`if Debug:`

第一个tag的作用是指定输入文件。接下来一行必须是 变量 = 文件名的格式。OKEGui会在批量处理任务的时候，自动替换文件名以生成不同的脚本。
第二个tag的作用是关闭Debug flag。OKEGui会保证用于压制的脚本，Debug flag永远是None（无论你判断if Debug == True还是 Debug == 1/2/3，都会正确执行else: res = mvf.Depth(res, depth=10)语句）。

如果平时脚本不写Debug功能（比如720p），可以通过添加无意义代码绕过：

`#OKE:DEBUG`\
`Debug = True`\
`if Debug:`\
`&nbsp&nbspDebug = False`\
`res.set_output()`
