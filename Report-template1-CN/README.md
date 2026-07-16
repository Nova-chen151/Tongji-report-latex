# 同济大学中文课程报告 LaTeX 模板

[English collection](../README.md) | [中文模板集](../README.zh-CN.md) | [English template](../Report-template1-EN/README.md)

这是一套适用于研究生课程论文与课程作业的中文 XeLaTeX 模板。它与英文版本使用相同的封面、目录和正文结构，仅保留语言差异；原作业正文和个人信息已替换为中性示例与集中占位字段。

## 模板预览

[![中文课程报告模板预览](../assets/report-template1-cn-preview.png)](main.pdf)

点击预览图可打开编译示例 PDF。

## 模板特点

- 同济大学标识与规范化课程报告封面
- 与英文模板对应的页面结构和标题层级
- 姓名、学号、教师、学院、课程和日期集中管理
- 首次单独运行 XeLaTeX 时也显示简洁目录
- 页眉保持为中性的“课程作业模板”
- 提供公式、表格、列表和章节组织示例

## 项目结构

```text
../
├── assets/                  # 三套模板共用的封面素材
│   ├── tongji_logo.png
│   └── top_left_logo.png
└── Report-template1-CN/
    ├── main.tex             # 模板入口
    ├── main.pdf             # 编译示例
    ├── latexmkrc            # XeLaTeX 配置
    └── README.md
```

## 环境要求

使用较新的 TeX Live、MacTeX、MiKTeX 或 TinyTeX，并确保可运行 XeLaTeX。模板主要使用 `ctex`、`geometry`、`graphicx`、`fancyhdr`、`hyperref`、`booktabs` 和 `amsmath` 等常用宏包。

## 快速使用

在 `main.tex` 的 `Template metadata` 区域修改以下字段：

```tex
\newcommand{\CourseName}{[课程名称]}
\newcommand{\ReportTitle}{[报告题目]}
\newcommand{\StudentName}{[学生姓名]}
\newcommand{\StudentID}{[学生学号]}
\newcommand{\InstructorName}{[任课教师]}
\newcommand{\SchoolName}{[学院名称]}
\newcommand{\ReportDate}{[年—月]}
```

在当前目录运行：

```bash
latexmk main.tex
```

清理辅助文件但保留 PDF：

```bash
latexmk -c main.tex
```

在 Overleaf 中使用时，请上传整个仓库，将 `Report-template1-CN/main.tex` 设为主文档，并选择 XeLaTeX。

## 定制建议

- 长标题可通过 `\CoverReportTitle` 手动分为两行
- 正文内容较多时优先调整结构，不要过度压缩字号和行距
- 若修改章节名称，使用 `latexmk` 重新生成真实目录和页码
- 共享图片位于 `../assets/`，移动素材后需同步修改路径

## 使用说明

模板仅提供排版框架。正式提交前，请删除或替换所有占位符和示例文字，核实数值、引用、课程声明及个人信息，并遵守课程的学术诚信要求。
