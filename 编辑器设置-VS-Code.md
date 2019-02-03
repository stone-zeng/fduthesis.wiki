# 编辑器设置 - Visual Studio Code

有些人比较喜欢在TexStudio之类的“集成开发环境”中写东西。有些人则更喜欢在纯文本的环境中写。

下面是VSCode的设置技巧。



# 安装 LaTeX Workshop 插件

打开VSCode，找到 扩展 ，搜索 `LaTeX Workshop`，安装，并重新启动VSCode。

这样，一旦你打开TeX文件，左边就会出现TeX扩展面板，里面有你需要的常用功能。



# 自定义设置

「Code-首选项-设置」，点击右上角的`{}`图标，切换到源代码模式。

将下面的东西复制到最后一个后花括号内：

```json
    "latex-workshop.latex.clean.onFailBuild.enabled": true,
    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "-outdir=%OUTDIR%",
                "%DOC%"
            ]
        },
        {
            "name": "pdflatex",
            "command": "pdflatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        },
        
    {
      "name": "xelatex",
      "command": "xelatex",
      "args": [
        "-synctex=1",
        "-interaction=nonstopmode",
        "-file-line-error",
        "%DOC%"
      ]
    },{
        "name": "lualatex",
        "command": "lualatex",
        "args": [
          "-synctex=1",
          "-interaction=nonstopmode",
          "-file-line-error",
          "%DOC%"
        ]
      },
        {
            "name": "bibtex",
            "command": "bibtex",
            "args": [
                "%DOCFILE%"
            ]
        }
    ],
    "latex-workshop.latex.recipes": [
        {
            "name": "LuaLaTeX Chain",
            "tools": [
                "lualatex",
                "bibtex",
                "lualatex",
                "lualatex"
            ]
        },
        {
            "name": "Latexmk Chain",
            "tools": [
                "latexmk"
            ]
        },
        {
            "name": "PdfLaTeX Chain",
            "tools": [
                "pdflatex",
                "bibtex",
                "pdflatex",
                "pdflatex"
            ]
        },
        {
            "name": "XeLaTeX Chain",
            "tools": [
                "xelatex",
                "bibtex",
                "xelatex",
                "xelatex"
            ]
        }
     
```

然后在说上面的东西都是做什么的：

1. `latex-workshop.latex.clean.onFailBuild.enabled`是说，如果编译失败，则清除临时文件。如果不想，则可以不加这一句。
2. `latex-workshop.latex.tools`里面列出了所有可能的工具：latex、pdflatex、xelatex、biblatex……这些工具和参数，如果不熟悉的话，可以去TexStudio的设置里面抄出来。
3. `latex-workshop.latex.recipes`定义了编译流程，其中第一个会被默认使用。对于本项目，我们将LuaLaTeX设置成默认。当然，你也可以将XeLaTeX设置为默认——将「XeLaTeX Chain」这一小节东西和「LuaLaTeX Chain」对调即可。

# 如何使用

打开一个tex文件，左侧会出现TeX扩展面板。

![](https://user-images.githubusercontent.com/7346324/52171382-0f322400-2797-11e9-88be-233160f143a4.png)

在面板的上面半部分中找到「Build LaTeX Project」，双击它；或者展开它并选择下面的「Recipe： XXX Chain」，即可编译。

如果编译失败，可以点击屏幕最下方的“错误/警告/提示”按钮查看详情。

![](https://user-images.githubusercontent.com/7346324/52171392-41dc1c80-2797-11e9-80d1-69000c3dd3b5.png)

# 自动格式化

我们当然希望能将LaTeX自动格式化为比较好看的样式。

但是需要提醒你的是，MacTeX自带的格式化工具稍微有些问题，需要安装一些Perl的依赖，可以看 https://github.com/James-Yu/LaTeX-Workshop/issues/725#issuecomment-411304030 。

如果是Mojave，有一个依赖（好像是homedir）安装会失败，从而导致不能用。

——世上无难事，只要肯放弃。