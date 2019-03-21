## 为什么会出现这个东西

按照国家标准：

> 无出版地的中文文献著录“出版地不详”，外文文献著录“S.l”，并置于方括号内。无出版地的电子资源可省略此项。
> 无出版者的中文文献著录“出版者不详”，外文文献著录“s.n”，并置于方括号内。无出版者的电子资源可省略此项。

所以，如果你的参考文献里面有大片的[S.l:s.n]，可以说明两个问题：

1. 你的模板严格按照国家标准行事
1. 你偷懒了，很多bib条目的出版者和出版地都没有写

## 怎么解决

自己补上！可以参考[这个bib文件](https://github.com/JosephPeng/BUAAthesis/blob/doc/data/bibs.bib)。

出版者是`publisher={XXX}`，出版地是`address={XXX}`

最后，如果是中文文献，需要在bib条目里面加上`language={zh}`，才能正确显示“出版者不详”/“出版地不详”。

## 常用出版者/出版地对照表

| 出版者 | 出版地 | 其他说明 | 
| :---: | :---: | :---: |
| Internet Society | Rosten | |
| Springer | Berlin | |
| ACM | New York |  |
| IEEE | Piscataway | |
| USENIX | Berkeley | |

欢迎补充