# 中国农业大学研究生学位论文 LaTeX 模板

> 该模板已经过实战检验。如果有任何需求或问题，欢迎在 [GitHub Issues](https://github.com/CBZ199671/cau-thesis-template/issues) 中留言，我会随时更新。**希望大家都能顺利毕业！**

[![在 Overleaf 中打开](https://img.shields.io/badge/Overleaf-一键使用-47A141?logo=overleaf&logoColor=white)](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fgithub.com%2FCBZ199671%2Fcau-thesis-template%2Freleases%2Fdownload%2Fv0.2.11%2Fcau-thesis-template-0.2.11-overleaf.zip&engine=xelatex&main_document=thesis.tex)
[![发布版本 v0.2.11](https://img.shields.io/badge/Release-v0.2.11-22577a)](https://github.com/CBZ199671/cau-thesis-template/releases/tag/v0.2.11)

面向中国农业大学中文学位论文的非官方模板。默认排版学术博士论文，也支持学术硕士、专业博士和专业硕士。使用 XeLaTeX 与 Biber，参考文献可在著者—出版年制和顺序编码制之间切换。

**[下载正式排版包](https://github.com/CBZ199671/cau-thesis-template/releases/download/v0.2.11/cau-thesis-template-0.2.11-clean.zip)** · [下载 Overleaf 预览包](https://github.com/CBZ199671/cau-thesis-template/releases/download/v0.2.11/cau-thesis-template-0.2.11-overleaf.zip) · [排版示例 PDF（13 页）](preview/thesis-example.pdf) · [空白模板 PDF（15 页）](preview/thesis-blank.pdf)

[![v0.2.11 实际编译结果，依次为含两位合作导师的封面、两级目录和图表正文。点击打开完整示例。](preview/overview.png)](preview/thesis-example.pdf)

示例中的姓名、学号和研究内容仅用于展示排版。空白模板保留未填写的合作指导教师栏，两份 PDF 均用正式字体编译。

[快速开始](#快速开始) · [封面与声明](#封面与声明) · [旧稿升级](#旧稿升级) · [盲审稿](#盲审稿) · [目录与页眉](#目录与页眉) · [文献引用](#文献引用) · [图表与公式](#图表与公式) · [分页检查](#分页检查) · [提交与装订](#提交与装订)

## v0.2.11 更新内容

2026 年 12 月 24 日发布。本版同步了此前未收入 v0.2.10 的版式调整，并重新编译了首页预览和两份 PDF。

| 位置 | 变化 |
| --- | --- |
| 封面 | 换用原始分辨率的 PDF 校名字标。单位代码和学号共用标签宽度，合作指导教师每人一行，续行左侧留空，右侧各有一条填写线。 |
| 独创性声明与使用授权 | 校准两段正文的换行、保密提示和三处签名日期栏，保留声明原文及生成式人工智能使用条款。 |
| 目录与导航 | 目录显示“第一章”等完整章号，节编号对齐章名起点。纸面列章、节两级，PDF 书签再列小节。 |
| 盲审稿 | 可复用同一份正文，隐藏指定封面字段和 PDF 作者，按需载入单独的匿名致谢与作者简介。 |
| 图表与分页 | 普通图表默认 `[!htb]`，可开启 `layoutcheck=true` 定位疑似页尾留白。补充连续图表、续表和页边界核对方法。 |

## 快速开始

### 本地正式排版

1. 解压正式排版包，进入包含 `thesis.tex` 的目录。准备含 XeLaTeX、latexmk、Biber、CTeX 和 `biblatex-gb7714-2015` 的 TeX 环境。
2. 确认系统有宋体（SimSun）、黑体（SimHei）和 Times New Roman。正式模式缺字体时会报错。数学字体采用 TeX Gyre Termes Math。
3. 在 `thesis.tex` 选学位类型与引用格式，在 `thesis-info.tex` 填封面。按需修改摘要、章节和后置部分，在 `bibliography.bib` 录入文献。
4. 在该目录执行以下命令，打开 `build/thesis.pdf` 检查结果。

```sh
latexmk -xelatex thesis.tex
```

默认入口使用下列设置。切换学位时，独立书脊 `spine.tex` 也要采用对应的学位和字体。

```latex
\documentclass[degree=doctor,type=academic,fontset=required,bibstyle=authoryear]{cauthesis}
```

| 选项 | 可选值 | 作用 |
| --- | --- | --- |
| `degree` | `doctor`（默认）、`master` | 封面和页眉显示博士或硕士 |
| `type` | `academic`（默认）、`professional` | 封面使用“专业名称”或“专业领域名称” |
| `fontset` | `required`（默认）、`fandol` | 正式字体或带警示的替代字体预览 |
| `bibstyle` | `authoryear`（默认）、`numeric` | 著者—出版年制或顺序编码制 |
| `layoutcheck` | `false`（默认）、`true` | 在日志中提示疑似过大的正文页底留白 |

### Overleaf 在线使用

[一键在 Overleaf 打开](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fgithub.com%2FCBZ199671%2Fcau-thesis-template%2Freleases%2Fdownload%2Fv0.2.11%2Fcau-thesis-template-0.2.11-overleaf.zip&engine=xelatex&main_document=thesis.tex) 会通过 [Overleaf 的 ZIP 导入功能](https://www.overleaf.com/devs)创建独立副本。手动上传时，请选择在线包，主文件设为 `thesis.tex`，编译器选 **XeLaTeX**。副本不会自动跟随 GitHub 更新。

- 在线包把入口放在 ZIP 根目录，由平台管理输出路径。第一章附一条校方规范的示例引用，写作时替换该句和文献条目。
- 两个包使用相同的 `cauthesis.cls`。在线包的论文和书脊入口均使用 `fontset=fandol`，正文页显示“PREVIEW ONLY”，窄书脊显示“预览／勿提交”。
- 替代字体会改变换行和分页。定稿时下载源文件，在具备正式字体的本机把相应入口改回 `fontset=required`，重新编译并核对分页。直接在本机编译在线包时，PDF 位于入口旁。

### 文件与写作顺序

两个 ZIP 各含 21 个写作文件。GitHub 仓库另有三份预览文件，编译不依赖它们。两个包均不含商业字体、私人论文、维护脚本或预生成的论文 PDF。

| 需要修改的内容 | 文件 |
| --- | --- |
| 学位、文献格式、章节及其顺序 | `thesis.tex` |
| 封面和书脊共用的信息 | `thesis-info.tex` |
| 中英文摘要、关键词、主要符号 | `frontmatter/` 下的 3 个文件 |
| 绪论、材料与方法、结果与分析、结论与展望 | `chapters/` 下的 4 个起始章节 |
| 参考文献及作者成果的数据 | `bibliography.bib` |
| 致谢、附录、作者简介 | `backmatter/` 下的 3 个文件 |
| 独立书脊和装订厚度 | `spine.tex` |
| 排版与校名字标 | `cauthesis.cls`、`assets/cau-wordmark.pdf` |
| 编译配置与 Git 忽略规则 | `latexmkrc`、`.gitignore` |
| 使用说明与许可 | `README.md`、`LICENSE`、`NOTICE.md` |

四章是写作起点。增删章节时同步调整 `thesis.tex` 中的 `\input{chapters/文件名}`。不需要图表清单或符号表时，分别移除 `\caulistoffiguresandtables` 或 `\input{frontmatter/symbols}`。空白稿未引用文献时出现 `Empty bibliography` 属于预期情况。

## 封面与声明

在 `thesis-info.tex` 中编辑已有的 `\thesissetup`。下面的虚构信息对应上方示例封面，实际使用时请逐项替换。`degree-name` 要填写所申请的学位门类及级别，例如“工学博士”，不会根据 `degree` 自动推断。

```latex
\thesissetup{
  title={中国农业大学学位论文排版示例},
  title-en={Typesetting Example for a CAU Graduate Thesis},
  author={示例作者},
  supervisor={\causupervisor{李明}{教授}},
  co-supervisor={\causupervisor{王晓华}{副教授}\\\causupervisor{赵宁}{研究员}},
  degree-name={工学博士},
  major={农业工程},
  direction={智能农业装备},
  college={工学院},
  student-id={20XX0000000},
  classification={},
  secrecy={},
  date={20XX年XX月}
}
```

### 合作指导教师的署名与填写

**校级规定**　合作指导教师署名最多 2 人，填写前核对学位评定分委员会遴选和研究生院备案情况。工程硕博士专项、高研院专项等校企联合项目按相应要求署名企业合作导师。见[研生〔2025〕1 号第 3 页，二、1（7）](https://gradsch1.cau.edu.cn/module/download/downfile.jsp?classid=0&filename=bdf8d062316f402c9b5d5c73c6ccd8b8.pdf#page=3)。

**填写方法**

- 只有指导教师时保留 `co-supervisor={}`，合作指导教师栏仍有横线。姓名和职称之间留一个普通空格，各自内部自然排版。
- 一位合作导师写作 `co-supervisor={\causupervisor{王晓华}{副教授}}`。多人时，在相邻两人的命令之间加 `\\`，不要用顿号或 `\mbox` 把多人挤在同一行。人数和资格以备案为准。
- 有合作导师时，所有导师都用 `\causupervisor{姓名}{职称}`。两列分别按最长姓名和最长职称的实际宽度对齐。较短的中文项在字间均分空白，西文或混合项在列内居中。自由文本可继续使用，无法自动拆成两列。
- 姓名和职称合计超过 67 mm 时会报 `Supervisor columns exceed cover width`。封面过高时会报 `Cover content is too tall`。先检查是否填入了多余说明、空行或重复换行，保留规定字号。

**两位合作指导教师如何分行**

本模板采用信息与电气工程学院论文管理老师建议的排法。第一位写在“合作指导教师：”右侧。每增加一位，模板就在“申请学位门类级别：”之前增加一整行。续行的左侧连冒号一起留空，右侧单独排姓名、职称和横线。无需手动插入空行。两位合作指导教师的效果如下。

| 左侧标签 | 右侧填写内容 |
| --- | --- |
| 指导教师： | 李明　教授 |
| 合作指导教师： | 王晓华　副教授 |
|  | 赵宁　研究员 |
| 申请学位门类级别： | 工学博士 |

[研究生院的 Word 附件](https://gradsch1.cau.edu.cn/art/2025/8/13/art_53277_1097893.html)只提示填写导师姓名和职称，未列两人分行样例。分行、空标签和横线是本模板依据学院反馈采用的排法。填写超过两行时，模板会保留输入并在日志中提醒核对人数。自由文本中的人数仍需要人工核对。

**封面与签名区如何核对**

- 校名字标来自学校“2025 冬”Word 模板，保留原图 3313 × 649 像素、黑白效果、裁剪和显示比例。PDF 内嵌无损压缩位图，按 103.5 mm 宽显示。自备同款字标可用 `\thesissetup{wordmark={文件路径}}` 指定。权利说明见 [NOTICE](NOTICE.md)。
- “学号”中间留两个汉字宽，右上两行的冒号和编号起点分别对齐。信息栏文字首行较标签下移 3 磅，末行基线距横线上缘 1.8 磅，线厚 0.72 磅。空栏、单行或多行共用这一规则。
- `\makecover` 后接 `\makedeclaration`。示例的独创性声明排 6 行，授权说明排 3 行，专用标点设置仅限这两段。提交前核对保密提示、作者和导师签名及日期，按学校要求本人签署。

以上固定页尺寸和行数来自 Word 样张的排版校准。后续正文遵循学校书写规范，正式正文采用小四宋体和固定 20 磅行距。

## 旧稿升级

**请同时更新 `cauthesis.cls` 和 `assets/cau-wordmark.pdf`。** 只换类文件、保留旧版 PNG 会触发 `School wordmark not found`。

1. 先保留自己的 `thesis-info.tex`、章节、摘要、文献库和后置内容。将新版类文件和 PDF 字标放到对应位置。若旧稿显式指定 `wordmark` 指向旧 PNG，移除该覆盖或更新路径。
2. 把导师字段改成上面的结构化写法。需要盲审功能时，合并新 `thesis.tex` 的身份字段处理及两处后置文件分支，保留自己的章节顺序和 `bibstyle` 选择。
3. 早期版本的摘要标题若仍用 `\caufrontchapter`，分别换成 `\cauabstractheading{摘\quad 要}` 和 `\cauabstractheading{Abstract}`。其他前置标题仍用 `\caufrontchapter`。
4. 执行 `latexmk -g -xelatex thesis.tex`，让目录、书签和引文重新生成。Overleaf 可选 **Recompile from scratch**。核对封面、声明、目录与所有因图表移动而改变的页面。

## 盲审稿

正式稿始终从 `thesis.tex` 编译。要共用正文生成另一份盲审稿，在模板根目录新建 `thesis-blind.tex`，只写两行。

```latex
\def\CAUBlindReviewMode{}
\input{thesis.tex}
```

运行 `latexmk -xelatex thesis-blind.tex` 生成 `build/thesis-blind.pdf`。在 Overleaf 可临时把主文件换成这个入口。恢复正式稿时切回 `thesis.tex`。

| 项目 | 盲审入口的处理 |
| --- | --- |
| 研究生、指导教师、合作指导教师、学号 | 清空这四个字段，保留封面栏位 |
| PDF 属性 | 清空作者、主题、关键词，保留题名 |
| 致谢、作者简介 | 仅在存在时载入 `backmatter/acknowledgements-blind.tex` 和 `backmatter/biography-blind.tex`，没有对应文件时省略该项 |
| 学院、专业、题目、正文、附录、图片、引用和文件名 | 保留原样，按学院盲审要求逐项复核 |

**此入口仅处理表中列出的项目。** 源文件仍有个人资料。交稿前检查最终 PDF 中的自引、成果描述、项目名称、图片内文字、文件属性及其他可能识别作者的信息。

## 目录与页眉

目录中的“第一章 绪论”与正文章号一致，`1.1` 的起点与“绪论”的“绪”对齐。缩进随实际章号宽度变化，长标题的续行与标题文字对齐，无编号条目齐左。目录显示章、节，PDF 书签显示到小节。正文默认双面打印时仍按左 30 mm、右 25 mm 排版，版芯中线距纸张左边 107.5 mm。

页眉字号为 9 磅，两侧文字之间至少保留一个字宽。遇到 `Running header is too wide` 时，若学院允许使用简题，可紧跟章标题写下列命令。

```latex
\chapter{需要完整保留在正文及目录中的较长章题}
\cauheadertitle{仅用于页眉的简题}
```

`\cauheadertitle` 应放在本章正文及分页之前，首页和续页均使用简题。`\chapter[简题]{完整题目}` 还会修改目录。无编号后置章节要单独设置页眉简题时，在 `\backmatter` 后配合 `\caustarchapter` 使用。页码保持居中，页脚距纸边 18 mm。

## 文献引用

按所在学院适用的通知选择 `bibstyle`。两种模式都使用 GB/T 7714—2015，切换时只改 `thesis.tex` 中原有的选项，不要再添加第二条 `\documentclass`。

| 设置 | 正文和文后列表 | 适用依据 |
| --- | --- | --- |
| `bibstyle=authoryear` | 括号内标作者和年份。文后先中文、后外文，各组按作者排序，各行齐左，无数字序号。 | [学校 2025 年修订规范](https://gradsch1.cau.edu.cn/art/2025/8/13/art_53277_1097893.html)第 7 页，模板默认值 |
| `bibstyle=numeric` | 按首次引用顺序统一编号，重复引用沿用原号。文后中外文合排，续行对齐条目正文。 | [信息与电气工程学院 2026 年下半年学位授予通知](https://ciee.cau.edu.cn/art/2026/7/13/art_50390_1122137.html)第六部分第 2 项 |

学院的这项要求只涉及参考文献。其他学院及其他批次请核对各自的通知。顺序编码制的入口示例如下。

```latex
\documentclass[degree=doctor,type=academic,fontset=required,bibstyle=numeric]{cauthesis}
```

切换后重新运行 `latexmk -xelatex thesis.tex`，或依次执行 XeLaTeX、Biber、XeLaTeX、XeLaTeX。现有引用键可以沿用。旧稿若手写作者、括号再配 `\citeyear*`，请先将标注改为标准引用命令，否则这些文字会原样保留。

| 需求 | 写法 |
| --- | --- |
| 引用一篇 | `\parencite{key}` 或 `\cite{key}` |
| 同处引用多篇 | `\parencite{key1,key2}` |
| 在叙述中引出作者 | `\textcite{key}` |
| 指明页码 | `\parencite[16]{key}` |
| 不同文献各有页码 | `\parencites[16]{key1}[28]{key2}` |

顺序编码制下，`\cite` 和 `\parencite` 生成上标方括号编号，多篇自动排序、压缩。`\textcite` 显示作者和行内编号，`\authornumcite` 显示作者和上标编号。页码位于方括号外。著者—出版年制下，`\textcite` 输出“作者（年份）”，其余常用括号式命令在同处逐篇列出作者和年份。

<details>
<summary>文献数据、著者—出版年制细节与特殊条目</summary>

在 `bibliography.bib` 填写实际阅读并核实的文献。`language` 按实际出版语言填写，中文为 `chinese`，英文为 `english`。单独设置 `langid` 不能可靠控制文献分组。下面只演示字段，使用时请替换成真实信息。

```bibtex
@article{key,
  author   = {作者甲 and 作者乙},
  title    = {文献题名},
  journal  = {期刊名称},
  year     = {2025},
  volume   = {1},
  number   = {1},
  pages    = {1-10},
  language = {chinese},
  langid   = {chinese}
}
```

- 著者—出版年制下，最多三名作者时全列，超过三名列首位并加“等”或“et al.”。多篇之间用分号分开，同一作者同年多篇由 Biber 加 a、b 等字母。多音姓氏及非拉丁文字的排序需要核实，必要时用 `sortname` 补充罗马化排序名。
- 多组引用可用 `\parencites`、`\cites` 和 `\textcites`。每个方括号页码对应紧随其后的整组引用键。共同页码与逐组页码避免混用。`\cite*`、`\parencite*` 只给出年份，限已在上下文明确作者的著者—出版年制表述。
- 专利用 `@patent`，在 `date={2024-01-02}` 中保留完整公开日。著者—出版年制下，文后仅在末尾列公开日，同年需要消歧时字母紧跟日期。
- 整种连续出版物用 `@periodical`，以 `editor` 填责任者。可写 `date={1957/1990}`、`volume={1-20}`、`number={1-12}`。开放范围可写 `date={1984/}`。期刊中的单篇论文用 `@article`。

</details>

### 作者简介与成果

普通栏目用 `\biographyitem{栏目}{内容}`。论文和专利等成果先录入文献库，再用独立的成果列表替换对应占位栏目。

```latex
\biographypublications{研究生期间发表的学术论文}{paper1,paper2}
\biographypublications{研究生期间申请的专利}{patent1}
```

每次调用都建立独立引用区段，复用所选文献格式。顺序编码制下各区段分别从 1 开始。只在简介中列出的成果不会自动进入正文参考文献表。作者简介中的学术论文只列正式发表或已有正式录用函的成果。

## 图表与公式

先在正文解释图表，再把对应环境放在引述段之后。普通 `figure` 和 `table` 省略位置参数时默认使用 `[!htb]`，允许原位、页顶或页底合排。显式位置参数优先。整页大图可用 `[!htbp]`。

```latex
\chapter{研究方法}
\section{方法原理}
\subsection{参数设置}

\begin{equation}
  \label{eq:sum}
  s_n = \sum_{k=1}^{n} k.
\end{equation}
式\eqref{eq:sum}给出求和表达式。图\ref{fig:sample}和表\ref{tab:sample}展示排版示例。

\begin{figure}
  \centering
  % 用 \includegraphics[width=.7\textwidth]{assets/图片文件名} 替换占位框
  \fbox{\rule{0pt}{25mm}\rule{50mm}{0pt}}
  \caption{图名}\label{fig:sample}
  \figurenote{必要的图注。}
\end{figure}

\begin{table}
  \centering
  \caption{表名}\label{tab:sample}
  \begin{tabular}{ll}
    \toprule
    项目 & 说明 \\
    \midrule
    示例项 & 待填写 \\
    \bottomrule
  \end{tabular}
  \tablenote{必要的表注。}
\end{table}
```

- **插图。** 图题放在图下，子图编号与说明合写为“(a) ……”，居中放在相应子图的横轴标题和专属图例下方。同排子图题对齐。图中西文和数字使用 Times New Roman。图注和表注按需添加，无注时省略整条命令。
- **表格。** 表题放在表上。`tabular`、`tabular*`、`tabularx` 和 `longtable` 自动切换为五号宋体。`p` 或 `X` 列内用 `\newline` 软换行，`\par` 分段。纯西文的段落列可用 `>{\cautablelatin}X`。窄表和表注可放入同宽的 `minipage`。
- **首次引述与连续图表。** 优先合排在同页或装订对页。图表延后多页时，先看同类浮动队列最前面的图表是否过大。避免连续使用 `[H]`、`\clearpage` 或为每节增加浮动屏障。确实跨入无关话题时，可加载 `placeins` 后在话题边界使用 `\FloatBarrier`。
- **长表。** 整表放不下时，在引述段后直接用 `longtable`，外层不要套浮动体或不可分页的盒子。只在完整数据行之间分页。续页沿用原表号、重印表头和单位，全表注放在最后一页。
- **长公式。** 高公式保留自然高度。`equation` 中的 `aligned`、`split` 和矩阵作为整体排版。长推导可放进 `align`，只在完整关系式之间局部使用 `\displaybreak`，编号随对应行。

<details>
<summary>续表示例和单元格间距</summary>

```latex
\begin{longtable}{ll}
\caption{记录字段与单位}\label{tab:fields}\\
\toprule 字段 & 单位 \\ \midrule
\endfirsthead
\caption*{续表~\thetable\quad 记录字段与单位}\\
\toprule 字段 & 单位 \\ \midrule
\endhead
\bottomrule
\endfoot
\bottomrule
\endlastfoot
室温 & ℃ \\
气压 & kPa \\
% 在此继续添加完整数据行
\end{longtable}
```

上例只在第一页用带编号的 `\caption` 和 `\label`，图表清单中仅出现一次。续页标题使用 `\caption*`。同一张表的各页列宽保持一致。

单元格按 Word 样张标定，中文或中英混排基线距离约 14.98 磅，纯 Times New Roman 段落约 13.28 磅。段前段后各 7.8 磅，相邻段落之间合并为 7.8 磅。表注首行缩进 18 磅，续行回到本区域左侧。


进一步参考 [LaTeX 项目组的浮动体说明](https://www.latex-project.org/publications/2014-FMi-TUB-tb111mitt-float-placement.pdf)和 [longtable 手册](https://tug.ctan.org/macros/latex/required/tools/longtable.pdf)。

</details>

## 分页检查

建议先让图表和正文自然合排，再查图片画布白边、强制分页、过高公式和不可拆分的表格。仅对确认无内容的外白边使用 `\includegraphics[trim=左 下 右 上,clip]{...}`，保留标尺和边框。连续两级标题应与后续正文一起排，检查图片所在页和前后页，避免章中出现大面积留白的独立图页。

可在原有类选项中加入 `layoutcheck=true`。日志里的 `Layout check: page ...` 提示同一章内疑似页尾留白超过 43 磅的页面。提示在该章下一页输出时生成，最后一页允许自然留白。前置页和 `\backmatter` 后的页面不参与估算，`\appendix` 恢复正文模式。

此功能根据页面盒子的自然高度估算，**不会改变排版**，也无法判断图片内部白边、页首碰线或所有实际基线距离。请以最新编译的 PDF 为准。正文页眉、页码和章首页另有 PDF 标记，便于区分页眉横线与图表边框。

### 图、表、公式及页顶页底的允许范围

下表是模板按学校 Word 样张和实际排版经验采用的复核范围。页顶与页底数值属于模板的校对标准。1 bp 对应 1 个 Word 磅。

| 检查项目 | 量法 | 参考距离 |
| --- | --- | --- |
| 图片至图题 | 图片可见下缘至图题可见上缘，计入图外白边 | 通常 5～12 磅 |
| 图题、图注、表题、表注内部 | 相邻文字基线，段前段后为零 | 固定 20 磅 |
| 图注或无注图题至正文、正文至表题、表注至正文 | 相邻文字基线 | 18～22 磅 |
| 表题至上底线 | 表题末行基线至上底线上缘 | 3～5 磅 |
| 下底线至表注或无注表格至正文 | 下底线下缘至首行基线 | 15～17 磅 |
| 公式外围 | 普通行与短行采用不同的公式外间距，公式本身高度另计 | 普通 8～12 磅，短行 5～7 磅 |
| 页顶 | 页眉末线下缘至首个可见正文、标题或图件上缘 | 续页 2～20 磅，章首页保留章标题上方留白 |
| 页底 | 末行正文、图题、图注或表注的主文字基线至页码基线 | 16～43 磅，仅章末页允许超过上限 |

正式稿保持 20 磅正文行距。不要靠移动页码、局部加大末段字距、调整 `\looseness` 或拉伸图文间距填页。以实际成品尺寸查看装订对页，比较段落交界、两页疏密和翻页衔接。模板没有自动调整对页行距或字距的功能。


## 提交与装订

- 依据[中国农业大学研究生院 2025 年修订规范及配套 Word 模板](https://gradsch1.cau.edu.cn/art/2025/8/13/art_53277_1097893.html)。该规范自 2026 年 1 月 1 日施行。提交时还需核对所在学院、培养项目和申请批次的通知。
- 主标题一般不超过 26 字，中英文对应。硕士中文摘要一般不超过 800 字，博士一般不超过 1500 字。关键词为 3 至 5 个，按中英文一一对应填写。
- 参考文献、致谢之后用 `\appendix` 进入附录。模板恢复附录 A、B 和 A-1、B-1 等编号，连续使用正文页码。请勿再次调用 `\mainmatter`。
- 双面打印，左边距 30 mm、右边距 25 mm，不自动镜像，不强制章首页位于奇数页。学术硕士用浅草绿色封面，学术博士用生命绿色，专业硕士用浅黄色，专业博士用厚土金色。纸色和实际厚度在装订时确认。
- 用 `latexmk -xelatex spine.tex` 单独生成 `build/spine.pdf`。12 mm 是示例宽度，按实际书厚修改 `paperwidth`。书脊不合并进正文 PDF。

封面长题目可用 `\\` 或 `\newline` 分行。生成书脊时自动去掉换行，PDF 题名元数据中换行转为空格。若需指定书脊的文字分组，可在 `\thesissetup` 中设置 `spine-title={作物{EIT}成像}`，花括号使缩写保持为一个横排单元。书脊题名须和实际题目一致。

## 验证与许可

本版使用 Windows 原生 TeX Live 2025、XeLaTeX 和 Biber 编译通用示例、空白模板和盲审入口。核对了合作导师分行、声明、目录和图表页，在线包在本地用 Fandol 试编译。本版未在 Overleaf 云端复测。字体版本或平台变化可能影响换行和分页。

本项目由社区维护，未经学校官方认证。原创代码与说明采用 [MIT 许可](LICENSE)。学校字标、声明及第三方材料的权利归原权利人，详见 [NOTICE](NOTICE.md)。学校原始文件和商业字体不随模板分发。
