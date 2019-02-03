# 安装 TeX 发行版 - macOS

## 安装Homebrew（可选）

Homebrew是Mac下的一个包/软件管理器，允许我们从“到官网下载安装包-双击安装包-将图标拖到右边”的软件安装流程中解放出来。只需要输入一行命令，等一小会儿，你需要的软件就安装好了。

不要被“输入一行命令”这个东西吓到了。放心，照着这个教程的话，你输入的东西都十分安全，99.999%的概率不会把你的Mac折腾坏。

1. 找到「启动台-其他-终端」，点击之。
2. 打开 https://brew.sh/index_zh-cn ，按照提示，将类似于`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`的命令粘贴到终端，回车。
3. 按照终端中的提示，输入个密码，等一会儿，就好了。这期间应该还会再自动下载一个XCode的什么东西。

## 安装MacTeX

如果你安装了Homebrew，请在终端中输入

```sh
brew cask install mactex
```

并等待进度条走完（安装包很大，会很久，建议找一个网络好的地方），输入密码，结束。

如果没有安装Homebrew，请去 https://tug.org/mactex/mactex-download.html 下载MacTeX的安装包，并根据安装向导安装。

安装完成后，告诉你一个好消息，MacTeX带的包非常全，你几乎不必再为“缺少包”而烦恼了。同时，fduthesis也已经安装好了。

## 安装TeXStudio（可选）

MacTeX里面带有一个很简单的编辑器。如果你想用一个更强大一些的编辑器，这里有TeXStudio可供你选择。当然，萝卜白菜各有所爱，Tex编辑器千千万万，你可以选取任意一个颜值高且用得顺手的编辑器。

如果你安装了Homebrew，请在终端中输入

```sh
brew cask install texstudio
```

并等待进度条走完。

如果你没有安装Homebrew，请去 http://www.texstudio.org 下载安装包，并根据安装向导进行安装。

# 更新（建议）

TeX各种包的作者都很勤快的。所以，刚刚安装过的包，可能不是最新的。如果你喜欢追新，那么可以按照下面的步骤将所有包升级到最新。

打开「启动台-Tex Live Utility」，同意一个东西，稍等一会儿，就会看到一个“可更新”列表。

![](https://user-images.githubusercontent.com/7346324/52171463-8320fc00-2798-11e9-8108-f13e5c9c7376.png)

右键，选择“更新所有软件包”，然后去喝杯茶/睡个觉吧！

# 说明

按照上述流程安装完毕，__fduthesis模板已经安装好了__，可以直接使用。不必再去看模板说明书里面的“安装”部分了。