# Tongji University Course Report LaTeX Templates

English | [简体中文](README.zh-CN.md)

This repository provides three reusable LaTeX templates for Tongji University course reports: a synchronized Chinese/English report pair and an additional Chinese report format with a fully editable LaTeX cover and originality statement. Personal identifiers and original assignment material have been removed and replaced with centralized placeholders and neutral typesetting examples.

## Preview

Click a preview to open the corresponding compiled PDF.

| Chinese Report | English Report | Chinese Report II |
|:---:|:---:|:---:|
| [![Chinese report preview](assets/report-template1-cn-preview.png)](Report-template1-CN/main.pdf) | [![English report preview](assets/report-template1-en-preview.png)](Report-template1-EN/main.pdf) | [![Chinese report II preview](assets/report-template2-preview.png)](Report-template2/main.pdf) |

### Anonymized Samples

The three original coursework reports are provided only for layout reference. Identity fields and document metadata have been removed, and every page is marked as a non-reusable sample.

| CV2X Course Report | Game Theory Coursework | Fault Coursework |
|:---:|:---:|:---:|
| [Open PDF](output/pdf/cv2x-course-report-anonymized-sample.pdf) | [Open PDF](output/pdf/game-theory-coursework-anonymized-sample.pdf) | [Open PDF](output/pdf/fault-coursework-anonymized-sample.pdf) |

## Features

- Professional A4 layouts with Tongji University visual elements
- Matching cover, contents, and body structures for the Chinese/English template pair
- Centralized fields for course, title, student, instructor, school, and date information
- Neutral running headers that do not expose report or personal metadata
- Minimal examples of sections, equations, tables, lists, contents, and references
- Shared repository-level image assets for cover elements and previews
- Reproducible compilation with `latexmk`
- Compatible with local LaTeX environments and Overleaf

## Repository Structure

```text
.
├── assets/
│   ├── tongji_logo.png               # Tongji University logo
│   ├── top_left_logo.png             # secondary cover mark
│   ├── report-template2-title.png     # restored generic calligraphic title
│   ├── report-template1-cn-preview.png
│   ├── report-template1-en-preview.png
│   └── report-template2-preview.png
├── Report-template1-CN/
│   ├── main.tex                      # Chinese template source
│   ├── main.pdf                      # compiled example
│   ├── latexmkrc                     # XeLaTeX configuration
│   └── README.md                     # template-specific guide
├── Report-template1-EN/
│   ├── main.tex                      # English template source
│   ├── main.pdf                      # compiled example
│   ├── latexmkrc                     # pdfLaTeX configuration
│   └── README.md                     # template-specific guide
├── Report-template2/
│   ├── main.tex                      # second Chinese template source
│   ├── main.pdf                      # compiled example
│   ├── references.bib                # example BibTeX database
│   ├── latexmkrc                     # XeLaTeX and BibTeX configuration
│   └── README.md                     # template-specific guide
├── output/pdf/
│   ├── cv2x-course-report-anonymized-sample.pdf
│   ├── game-theory-coursework-anonymized-sample.pdf
│   └── fault-coursework-anonymized-sample.pdf
│                                      # anonymized, watermarked samples
├── README.md                         # English documentation
└── README.zh-CN.md                   # Chinese documentation
```

## Requirements

Use a current LaTeX distribution such as TeX Live, MacTeX, MiKTeX, or TinyTeX.

- `Report-template1-CN`: XeLaTeX
- `Report-template1-EN`: pdfLaTeX
- `Report-template2`: XeLaTeX and BibTeX

The templates rely on common packages including `ctex`, `geometry`, `graphicx`, `fancyhdr`, `hyperref`, `booktabs`, and `amsmath`. The second Chinese template additionally uses `tabularx` and `cite`; its cover and originality statement are generated directly by LaTeX.

## Quick Start

1. Clone or download the complete repository.
2. Keep the template folders and shared `assets/` directory in their current relative positions.
3. Choose a template and edit the metadata block near the beginning of its `main.tex`.
4. Replace all bracketed placeholders and example report text.
5. Compile the document and inspect the final PDF.

The Chinese/English template pair uses fields such as:

```tex
\newcommand{\CourseName}{[Course Name]}
\newcommand{\ReportTitle}{[Report Title]}
\newcommand{\StudentName}{[Student Name]}
\newcommand{\StudentID}{[Student ID]}
\newcommand{\InstructorName}{[Instructor Name]}
\newcommand{\SchoolName}{[School Name]}
\newcommand{\ReportDate}{[Month, Year]}
```

The second Chinese template uses lowercase commands such as `\reporttitle`, `\studentid`, `\studentname`, and `\reportyear`. See the README inside each template folder for the exact fields.

## Compilation

Using `latexmk` from the selected template directory is recommended:

```bash
cd Report-template1-CN
latexmk main.tex
```

The same command works in the other two template folders because each folder includes its own `latexmkrc`.

To remove auxiliary files while keeping `main.pdf`:

```bash
latexmk -c main.tex
```

For Overleaf, upload the complete repository, select the desired `main.tex` as the main document, and choose the compiler listed in the Requirements section.

## Customization Guidelines

- **Title:** Split a long cover title with the dedicated cover-title command instead of reducing the font size.
- **Metadata:** Keep personal information in the metadata block; do not duplicate it in headers or body text.
- **Contents:** Recompile with `latexmk` after changing section titles so page numbers and bookmarks stay current.
- **Assets:** If the shared asset directory is moved again, update `\graphicspath` in the relevant source files. The second Chinese template uses only the sanitized generic title image and does not use an external cover PDF.
- **References:** Keep `Report-template2/references.bib` beside its `main.tex` and verify every citation before submission.
- **Length:** Prefer concise revision and clear section structure over aggressive margin or font-size reduction.

## Submission Note

This repository provides a writing and typesetting framework rather than course-specific academic or legal guidance. Before submission, remove every placeholder, replace all example text and values, verify citations and declarations. Use of university visual elements should comply with applicable Tongji University requirements.
