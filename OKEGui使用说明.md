## 目录
1. [安装](https://github.com/LittlePox/OKEGui/wiki/OKEGui%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E#%E5%AE%89%E8%A3%85)
2. [需要文件准备](https://github.com/LittlePox/OKEGui/wiki/OKEGui%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E#%E9%9C%80%E8%A6%81%E6%96%87%E4%BB%B6%E5%87%86%E5%A4%87)
3. [载入并运行任务](https://github.com/LittlePox/OKEGui/wiki/OKEGui%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E#%E8%BD%BD%E5%85%A5%E5%B9%B6%E8%BF%90%E8%A1%8C%E4%BB%BB%E5%8A%A1)
4. [常见错误检查](https://github.com/LittlePox/OKEGui/wiki/OKEGui%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E#%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF%E6%A3%80%E6%9F%A5)

## 安装

1. OKEGui需要.NET 4.5。Windows 8/Windows Server 2012及以上自带；Windows 7和Windows Server 2008需要自行安装:https://www.microsoft.com/zh-cn/download/details.aspx?id=30653

2. OKEGui自带的qaac工具依赖Apple Quicktime. 这点请确保你的机器按照压制组需要正确安装了iTunes或者QT Lite: https://www.free-codecs.com/qt_lite_download.htm

3. 下载最新Release的zip压缩包，解压到一个纯英文目录下。双击其中OKEGui.exe，如果能正确运行显示出窗口，即安装成功。

## 需要文件准备

OKEGui每一批任务需要准备3个文件。这三个文件需要放在同一个文件夹内，通常建议放在蓝光的BDMV目录下。

### 编码器文件
编码器文件一般为x265.exe/x265_10b.exe，名称随意。目前OKEGui只支持x265编码。

### vpy脚本文件
vpy脚本文件指定了预处理方式。OKEGui要求vpy文件中含有两个固定的tag：

`#OKE:INPUTFILE`\
`a = "00000.m2ts"`\
`......`

`#OKE:DEBUG`\
`Debug = True`\
`if Debug:`\
`......`

第一个tag的作用是指定输入文件。接下来一行必须是 变量 = 文件名的格式。OKEGui会在批量处理任务的时候，自动替换文件名以生成不同的脚本。

第二个tag的作用是关闭Debug flag。OKEGui会保证用于压制的脚本，Debug flag永远是None（无论你判断if Debug == True还是 Debug == 1/2/3，都会正确执行else: res = mvf.Depth(res, depth=10)语句）。

如果平时脚本不写Debug功能（比如720p），可以通过添加无意义代码绕过：

`#OKE:DEBUG`\
`Debug = True`\
`res.set_output()`

### json文件
安装包里有两个样例json文件以供参考。json文件里的项目有：
* Version，固定写2即可。
* ProjectName，自行填写。
* EncoderType，必须写"x265"。
* Encoder，填写编码器的完整名称。比如你使用的编码器是x265_10b_Yukki_Mod.exe，那么填写"x265_10b_Yukki_Mod.exe"。编码器**必须**跟json文件放在同一个目录下。
* EncoderParam，编码器参数。不需要写--y4m 和 --output。
* ContainerFormat，可选"mp4"和"mkv"。
* VideoFormat，必须写"hevc"。
* AudioTracks是一个json array。其中，json适用的源有几条音轨，这个array必须有几个项目。OKEGui会自动跳过空音轨或者重复音轨（适用于那些每个原盘双音轨，但是只有部分集是评论，其他集是重复的原盘），但是你依旧需要给出每条音轨的参数：
* * TrackId，原盘中该音轨的位置，从0开始。如果想打乱原盘顺序封装，只需要将原盘中TrackId靠后的音轨，放在数组前面即可。
* * OutputCodec，可选"flac", "aac", "ac3"。（未来将添加"dts"）
* * Bitrate，选择aac时候，可以指定码率。默认是192Kbps。
* * SkipMuxing，是否强制不封装这条音轨。比如原盘5.1音轨另外走mka，就可以用这个指定跳过封装。
* * Language，语言。默认"jpn"，可选"eng", "chn", ...

* InputScript，输入脚本的全名。脚本文件**必须**跟json文件放在同一目录下。
* Fps，脚本输出的帧率。可选23.976, 29.970, 59.940。
* FpsNum和FpsDen，当帧率不是上述三种之一时候，按照vspipe输出的帧率填写。比如24和1，代表24.000fps
* IncludeSub: 是否添加字幕，可选 true/false。默认false，不添加。
* SubtitleLanguage: 字幕的语言。默认"jpn"，可选"eng"。目前无法指定多条字幕的细节；所以如果原盘有多条字幕，且不同语言，请不要用OKEGui添加字幕。

## 载入并运行任务

1. OKEGui可以压制不同后缀名的源。除了原盘的m2ts，还可以以mkv等作为源文件。如果原盘不是一集一个m2ts的，可以先通过remux，封装出一集一个mkv文件的样式来压制。如果压制的文件需要章节，请提前抽取章节文件。命名为与源文件同名的txt，比如00000.m2ts->00000.txt, EP01.mkv->EP01.txt
2. 负责压制的组员，必须先检查确保自己的机器上，vpy能正确输出，且画面正常。
3. 点击新建任务按钮：
* 选择OKEGui项目文件，载入json文件。如果载入成功，界面会显示任务项目的一些摘要。如果失败，按照报错信息修改json文件，并确保vpy和编码器文件在同一目录，重新尝试载入。成功后点击下一步。
* 选择VapourSynth脚本文件。这一步自动填入，只需要再次确认下脚本是否正确。点击下一步。
* 选择输入文件。输入文件就是待压制的视频源。OKEGui可以多选文件，也可以在选择一个文件之后，再次点击“打开文件”选择其他的文件。选择错了可以点击并删除。通常技术总监交代任务时候，会指定这套方案适用于哪些m2ts文件。点击下一步。
* 选择编码器。这一步是自动载入的。仅需要确认信息无误即可。
* 选择输出格式。这一步是自动载入的。输出的音轨只显示主音轨格式。同时，该页面也会再次提醒你准备好章节文件。点击完成。
4. 当前页面上应该已经添加了刚刚指定的所有压制任务，每个源文件一个。如果还需要添加其他方案的压制任务，重复2。
5. 如果需要多开，点击右下角“新建工作单元”和“删除工作单元”调整同时运行的任务数量。
6. 点击“运行”开始压制任务。

## 常见错误检查

1. 如果在载入json文件之后，出现非常混乱的报错，通常是因为json文件有语法错误。
2. 如果指定输入文件后，提示“添加多个输入文件请确保VapourSynth脚本使用OKE提供的模板。”，说明vpy文件里没有#OKE:INPUTFILE。
3. 如果编码后弹窗出错，状态改为“音轨数不一致”，说明json里指定的音轨数量，和原盘中实际抽取出的数量不一致。json里音轨数量必须和原盘里的完全一致；不想封装的可以用SkipMuxing : true来跳过封装。
4. 如果编码后弹窗出错，状态改为“x265出错”，说明x265编码报错。如果是任务开头出现问题，多半是编码器参数写错了。
5. 如果编码后弹窗出错，状态改为“vpy出错”，说明vpy脚本解读错误。
6. 其他未知错误，如果造成程序崩溃或者任务中断，请开任务管理器，先看看是否还有vspipe.exe/x265.exe在占用运算资源（记得汇报这一点），再手动掐掉。部分错误发生的之后，程序将跳过出错任务，继续跑完接下来的任务。
7. 汇报未知错误的时候，请尽可能还原所用的json/vpy/exe，以及源的m2ts类型。（帧率，音轨数量，是否有字幕，是否准备了章节）

