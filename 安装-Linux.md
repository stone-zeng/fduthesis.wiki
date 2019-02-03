Linux 发行版太多了啊…… 下面只说一下 Debian系列，包括Debian/Ubuntu/ElementaryOS/深度OS…… 其他系列，例如RedHad系，请照葫芦画瓢。

# 安装

我们可以利用包管理器的自动解决依赖的特性，一键安装好全部环境。

打开终端，输入

```
sudo apt update && apt install texlive-full texstudio texlive-latex-recommended texlive-xetex texlive-luatex texlive-latex-extra -y
```

然后等上几个小时（因为比较大嘛），就安装好了。

# 注意

虽然安装的是 full ，带有很全的各种模板和包，但我好像没有找到tex的包管理工具。所以fduthesis模板还需要手动安装一下。
