# 同济大学课程报告 LaTeX 模板集

[English](README.md) | 简体中文

本仓库提供三套可复用的同济大学课程报告模板：一组版式相互对应的中英文报告模板，以及一套使用纯 LaTeX 生成可编辑封面和原创性声明的中文报告模板。个人身份信息与原作业内容均已删除，并替换为集中管理的占位字段和中性排版示例。

## 模板预览

点击预览图可打开对应的编译示例 PDF。

| 中文报告 | 英文报告 | 中文报告（二） |
|:---:|:---:|:---:|
| [![中文报告预览](assets/report-template1-cn-preview.png)](Report-template1-CN/main.pdf) | [![英文报告预览](assets/report-template1-en-preview.png)](Report-template1-EN/main.pdf) | [![中文报告二预览](assets/report-template2-preview.png)](Report-template2/main.pdf) |

### 匿名样例

三份原课程作业仅用于展示完整报告效果。所有样例均已移除身份字段和文档元数据，并在每一页加入不可直接复用的提示水印。

| CV2X 课程报告 | 博弈论课程作业 | 故障课程作业 |
|:---:|:---:|:---:|
| [打开 PDF](output/pdf/cv2x-course-report-anonymized-sample.pdf) | [打开 PDF](output/pdf/game-theory-coursework-anonymized-sample.pdf) | [打开 PDF](output/pdf/fault-coursework-anonymized-sample.pdf) |

## 模板特点

- 采用 A4 页面并融合同济大学视觉元素
- 中英文模板具有对应的封面、目录和正文结构
- 集中管理课程、题目、学生、教师、学院和日期信息
- 页眉保持中性，不显示报告题目或个人信息
- 提供章节、公式、表格、列表、目录和参考文献的最小示例
- 仓库根目录统一存放封面元素与预览图等共享图片素材
- 使用 `latexmk` 实现可复现编译
- 兼容本地 LaTeX 环境与 Overleaf

## 仓库结构

```text
.
├── assets/
│   ├── tongji_logo.png               # 同济大学标识
│   ├── top_left_logo.png             # 封面辅助标识
│   ├── report-template2-title.png     # 恢复后的通用书法标题
│   ├── report-template1-cn-preview.png
│   ├── report-template1-en-preview.png
│   └── report-template2-preview.png
├── Report-template1-CN/
│   ├── main.tex                      # 中文模板源码
│   ├── main.pdf                      # 编译示例
│   ├── latexmkrc                     # XeLaTeX 配置
│   └── README.md                     # 模板使用说明
├── Report-template1-EN/
│   ├── main.tex                      # 英文模板源码
│   ├── main.pdf                      # 编译示例
│   ├── latexmkrc                     # pdfLaTeX 配置
│   └── README.md                     # 模板使用说明
├── Report-template2/
│   ├── main.tex                      # 中文模板二源码
│   ├── main.pdf                      # 编译示例
│   ├── references.bib                # BibTeX 示例数据库
│   ├── latexmkrc                     # XeLaTeX 与 BibTeX 配置
│   └── README.md                     # 模板使用说明
├── output/pdf/
│   ├── cv2x-course-report-anonymized-sample.pdf
│   ├── game-theory-coursework-anonymized-sample.pdf
│   └── fault-coursework-anonymized-sample.pdf
│                                      # 匿名化并带水印的作业样例
├── README.md                         # 英文说明
└── README.zh-CN.md                   # 中文说明
```

## 环境要求

建议使用较新的 TeX Live、MacTeX、MiKTeX 或 TinyTeX。

- `Report-template1-CN`：XeLaTeX
- `Report-template1-EN`：pdfLaTeX
- `Report-template2`：XeLaTeX 与 BibTeX

模板主要依赖 `ctex`、`geometry`、`graphicx`、`fancyhdr`、`hyperref`、`booktabs` 和 `amsmath` 等常用宏包。中文模板二还使用 `tabularx` 和 `cite`，其封面与原创性声明均由 LaTeX 直接生成。

## 快速使用

1. 克隆或下载完整仓库。
2. 保持模板目录与共享 `assets/` 目录的相对位置不变。
3. 选择一套模板，修改其 `main.tex` 开头附近的元数据区域。
4. 替换全部方括号占位符和示例正文。
5. 编译文档并检查最终 PDF。

中英文模板使用以下集中字段：

```tex
\newcommand{\CourseName}{[课程名称]}
\newcommand{\ReportTitle}{[报告题目]}
\newcommand{\StudentName}{[学生姓名]}
\newcommand{\StudentID}{[学生学号]}
\newcommand{\InstructorName}{[任课教师]}
\newcommand{\SchoolName}{[学院名称]}
\newcommand{\ReportDate}{[年—月]}
```

中文模板二使用 `\reporttitle`、`\studentid`、`\studentname` 和 `\reportyear` 等小写命令。准确字段请查看各模板目录内的 README。

## 编译方法

推荐进入所选模板目录后使用 `latexmk`：

```bash
cd Report-template1-CN
latexmk main.tex
```

另外两套模板可使用相同命令，因为每个目录都包含相应的 `latexmkrc`。

清理辅助文件但保留 `main.pdf`：

```bash
latexmk -c main.tex
```

在 Overleaf 中使用时，请上传完整仓库，将目标 `main.tex` 设为主文档，并按照“环境要求”选择编译器。

## 定制建议

- **题目：** 长标题应通过封面标题命令手动换行，不建议直接缩小字号。
- **元数据：** 个人信息只应保存在集中字段区域，不要在页眉或正文中重复填写。
- **目录：** 修改章节标题后应使用 `latexmk` 重新编译，以更新目录页码和书签。
- **素材：** 若再次移动共享素材目录，需要同步修改相关源码中的 `\graphicspath`；中文模板二仅使用已脱敏的通用书法标题图片，不使用外部封面 PDF。
- **参考文献：** `Report-template2/references.bib` 应与其 `main.tex` 保持同级，并在提交前核查全部引用。
- **篇幅：** 内容过长时应优先精简文字和优化章节结构，避免过度缩小字号或页边距。

## 提交说明

本仓库仅提供写作与排版框架，不构成针对具体课程的学术或法律指导。正式提交前，请删除全部占位符，替换所有示例文字和数值，核查引用与声明。同济大学视觉元素的使用应符合学校相关要求。
