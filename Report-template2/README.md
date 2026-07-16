# 同济大学中文课程报告 LaTeX 模板（二）

[English collection](../README.md) | [中文模板集](../README.zh-CN.md)

这是一套使用纯 LaTeX 生成封面与原创性声明的中文 XeLaTeX 报告模板，适用于课程论文、技术综述和专题作业。原作业内容、代码、数据与插图已删除，封面字段、签名和日期均使用集中占位信息。

## 模板预览

[![中文课程报告模板二预览](../assets/report-template2-preview.png)](main.pdf)

点击预览图可打开编译示例 PDF。

## 模板特点

- 封面和原创性声明无需任何外部 PDF，可直接编辑
- 题目、学号和姓名填写线具有相同起点、终点和长度
- 集中设置报告题目、姓名、学号和日期
- 首次单独运行 XeLaTeX 时也显示简洁目录
- 提供中文章节层级、公式、表格和 BibTeX 引用示例
- 页眉不显示个人信息或原报告题目

## 项目结构

```text
../
├── assets/
│   └── report-template2-title.png  # 通用书法标题字形
└── Report-template2/
    ├── main.tex                    # 模板入口
    ├── main.pdf                    # 编译示例
    ├── references.bib              # BibTeX 数据
    ├── latexmkrc                   # XeLaTeX + BibTeX 配置
    └── README.md
```

## 环境要求

使用较新的 TeX Live、MacTeX、MiKTeX 或 TinyTeX，并确保可运行 XeLaTeX 和 BibTeX。模板主要使用 `ctex`、`geometry`、`fancyhdr`、`tabularx`、`hyperref` 和 `cite` 等宏包。

## 快速使用

在 `main.tex` 的 `Template metadata` 区域填写信息：

```tex
\newcommand{\reporttitle}{请填写报告题目}
\newcommand{\shortreporttitle}{请填写报告题目}
\newcommand{\studentid}{请填写学号}
\newcommand{\studentname}{请填写姓名}
\newcommand{\reportyear}{20XX}
\newcommand{\reportmonth}{XX}
\newcommand{\reportday}{XX}
```

在当前目录运行：

```bash
latexmk main.tex
```

若需要手动编译：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

清理辅助文件但保留 PDF：

```bash
latexmk -c main.tex
```

在 Overleaf 中使用时，请同时上传 `Report-template2` 与根目录的 `assets`，将 `main.tex` 设为主文档，并选择 XeLaTeX。

## 封面与参考文献

- 封面和原创性声明均写在 `main.tex` 中，不依赖外部底版 PDF
- `assets/report-template2-title.png` 仅保留原模板“课程报告”四个通用字的书法字形，不含课程或个人信息
- `references.bib` 与 `main.tex` 位于同一级目录
- 修改引用后应使用 `latexmk` 完成多次编译

## 使用说明

模板仅提供排版框架。正式提交前，请替换所有占位符和示例文字，核实引用、原创性声明、AI 使用说明及个人信息，并遵守课程与学校的学术诚信要求。
