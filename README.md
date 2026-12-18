# 以太 MD · Aether MD

面向 Windows 的本地 Markdown 编辑器。阅读和写作共用一个页面，单击正文就能修改，表格和代码块也可以原位编辑。文档保存在本地，随时可以用其他文本编辑器打开。

**Windows x64**　[下载最新版本](https://github.com/ECH1999/Aether-MD/releases/latest) · [版本记录](https://github.com/ECH1999/Aether-MD/releases) · [反馈问题](https://github.com/ECH1999/Aether-MD/issues)

## 下载与使用

| v1.0.4 | 适用场景 |
| --- | --- |
| [安装版 · setup.exe](https://github.com/ECH1999/Aether-MD/releases/download/v1.0.4/Aether-MD-1.0.4-windows-x64-setup.exe) | 日常使用。安装后可在 Windows 默认应用设置中将 `.md` 文件关联到以太 MD。 |
| [便携版 · portable.exe](https://github.com/ECH1999/Aether-MD/releases/download/v1.0.4/Aether-MD-1.0.4-windows-x64-portable.exe) | 下载后直接运行，适合先试用。 |

两个版本均依赖 Microsoft Edge WebView2 Runtime。程序尚未进行数字签名，Windows 可能提示发布者未知。可下载 [SHA256SUMS.txt](https://github.com/ECH1999/Aether-MD/releases/download/v1.0.4/SHA256SUMS.txt) 核对文件。

按 **Ctrl+O** 打开文档，单击左侧目录跳转到章节。按 **Ctrl+S** 保存，按 **F11** 隐藏工具栏和目录，进入专注模式。

## 编辑与导航

| 想做什么 | 如何操作 |
| --- | --- |
| 整理长文档 | 单击目录箭头折叠或展开子章节。用 `Ctrl+F` 查找，`Ctrl+H` 替换。 |
| 标记重点 | 选中文字后右键选择格式。用 `Ctrl+Shift+H` 切换高亮，`Ctrl+E` 切换行内代码，`Ctrl+K` 插入链接。 |
| 修改表格 | 单击单元格编辑，`Tab` 前往下一格，`Shift+Enter` 在格内换行。 |
| 编辑代码 | 单击代码直接输入。右下角可修改语言或复制代码，复制时保留缩进和空行，省去首尾的 Markdown 标记。 |
| 查看源码 | 按住 `Alt` 单击代码块、表格单元格或独立图片，查看对应的 Markdown 标记。 |
| 重命名文档 | 单击标题栏文件名或按 `F2`，输入新名称后按 `Enter` 确认。 |

代码块支持 Python、Rust、C/C++ 等语言的语法高亮。写 TruckSim 参数时可用 `par` 标记，编辑器会按通用规则区分参数名、数字、字符串和注释。若要保留纯文本显示，使用 `text`。

## 六款元素主题

从工具栏的 **Aa** 菜单切换主题和字号。目录左上角的方格显示当前元素的原子序数和符号。开启彩色标题后，目录标记与对应的标题同色。下次启动会恢复上次选择的主题。

以下截图展示同一篇《城市里的慢行路线》，点击可查看大图。

| 06 · C 碳 | 15 · P 磷 |
| --- | --- |
| ![碳主题，深灰底色搭配金色和珊瑚红标题](screenshots/dark.png) | ![磷主题，近黑底色搭配浅叶绿和雾蓝标题](screenshots/terminal.png) |
| **29 · Cu 铜** | **47 · Ag 银** |
| ![铜主题，暖色纸面搭配青铜绿和赤铜红](screenshots/warm.png) | ![银主题，银灰色界面搭配蓝色标题](screenshots/paper.png) |
| **80 · Hg 汞** | **88 · Ra 镭** |
| ![汞主题，暖杏、银白和辰砂红区分三级标题](screenshots/mercury.png) | ![镭主题，深蓝背景搭配亮蓝和薄荷绿标题](screenshots/cyan.png) |

## 文件、图片与恢复

支持 UTF-8 编码的 `.md`、`.markdown` 和 `.txt` 文件，单个文件最大 **20 MiB**。应用提供异常退出后的草稿恢复，并在检测到文件被外部修改时提示冲突。正文高亮采用 `==重点内容==` 扩展语法，其他阅读器可能显示原始标记。

插入图片前，可先选中一行内的文字作为图片描述。插入文档目录之外的图片时，应用将图片复制到文档旁的同名 `.assets` 文件夹，Markdown 里只写相对路径。例如，给 `行程.md` 插入一张外部图片后，文档中会出现类似这样的引用：

~~~markdown
![从旧书店到河岸的步行路线](行程.assets/route.png)
~~~

方括号中的文字是图片的替代文本。需要常显图注时，在图片后空一行，再写一段说明。

单击独立图片可调整大小和居中方式，显示偏好保存在本机。选中图片后按 `Delete` 只移除文档中的引用，原图仍在磁盘上。**迁移文档时，请一并复制图片文件夹，保持相对路径不变。**

## 技术架构

以太 MD 使用 **Rust + Tauri 2** 构建 Windows 桌面应用。Rust 负责与本地文件系统交互，TypeScript 编辑界面运行在 WebView2 中，两端通过 Tauri 命令交换文档内容和结构信息。

| 组件 | 在以太 MD 中的职责 |
| --- | --- |
| Rust · Tauri 2 | 管理桌面窗口和文件对话框，处理文档读写、重命名、图片导入、草稿恢复和保存冲突。 |
| Microsoft Edge WebView2 | 在桌面窗口内运行随应用打包的 HTML、CSS 和 JavaScript。 |
| TypeScript · CodeMirror 6 · Lezer | 管理光标、选区、输入和撤销历史，解析编辑中的 Markdown 语法，并在正文中显示格式。 |
| pulldown-cmark | 在 Rust 端提取标题层级、文本位置和内容块，供目录跳转、表格及代码块预览使用。 |
| highlight.js · DOMPurify | 前者为代码着色，后者在显示预览前按允许列表过滤 HTML。 |

**以编辑表格为例**，打开文件时，Rust 返回 Markdown 原文和表格所在的文本范围。编辑器在该位置显示表格。修改单元格时，编辑器同步更新对应的 Markdown 文本。保存时，Rust 将更新后的文本写回本地文件。

## 反馈

欢迎在 [Issues](https://github.com/ECH1999/Aether-MD/issues) 提交问题或建议。请注明 Windows 版本、以太 MD 版本、复现步骤和预期结果。附上截图或示例文档前，请移除个人信息和敏感内容。
