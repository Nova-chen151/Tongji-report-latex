# Tongji University English Course Report Template

[English collection](../README.md) | [中文模板集](../README.zh-CN.md) | [Chinese template](../Report-template1-CN/README.md)

A reusable English LaTeX template for graduate course reports and assignments. It shares the same cover composition, table-of-contents structure, and body layout as the Chinese version; only the language differs. Original assignment material and personal identifiers have been replaced with neutral examples and centralized placeholders.

## Preview

[![English course report template preview](../assets/report-template1-en-preview.png)](main.pdf)

Click the preview to open the compiled example PDF.

## Features

- Tongji University visual identity and structured report cover
- Layout synchronized with the Chinese template
- Centralized course, title, student, instructor, school, and date fields
- Neutral running header without personal or report metadata
- Compact examples of equations, tables, lists, and section hierarchy
- Compatible with local LaTeX environments and Overleaf

## Repository Structure

```text
../
├── assets/                  # shared cover graphics
│   ├── tongji_logo.png
│   └── top_left_logo.png
└── Report-template1-EN/
    ├── main.tex             # template entry point
    ├── main.pdf             # compiled example
    ├── latexmkrc            # pdfLaTeX configuration
    └── README.md
```

## Requirements

Use a current TeX Live, MacTeX, MiKTeX, or TinyTeX installation with pdfLaTeX. The template uses common packages including `geometry`, `graphicx`, `fancyhdr`, `hyperref`, `booktabs`, and `amsmath`.

## Quick Start

Edit the `Template metadata` block in `main.tex`:

```tex
\newcommand{\CourseName}{[Course Name]}
\newcommand{\ReportTitle}{[Report Title]}
\newcommand{\StudentName}{[Student Name]}
\newcommand{\StudentID}{[Student ID]}
\newcommand{\InstructorName}{[Instructor Name]}
\newcommand{\SchoolName}{[School Name]}
\newcommand{\ReportDate}{[Month, Year]}
```

Compile from this directory:

```bash
latexmk main.tex
```

Remove auxiliary files while keeping the PDF:

```bash
latexmk -c main.tex
```

For Overleaf, upload the complete repository, select `Report-template1-EN/main.tex` as the main document, and use pdfLaTeX.

## Customization Guidelines

- Split long cover titles manually with `\CoverReportTitle`
- Prefer concise editing over reducing the font size or page margins
- Recompile with `latexmk` after changing section titles so the contents stay current
- Shared graphics are stored in `../assets/`; update the path if the asset directory is moved again

## Academic Use

This repository provides a writing and typesetting framework. Before submission, replace all placeholders and example text, verify numerical claims and citations, and comply with the applicable course and academic-integrity requirements.
