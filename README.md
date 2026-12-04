# LaTeX Thesis Template (Bachelor's and Master's degree)

LaTeX template for Bachelor's and Master's theses at the Università degli Studi di Bergamo (UniBG), easy to adapt to any other university.

## Features

- `book` class, 12 pt, A4, two-sided (`openright`), 3 cm margins, 1.5 line spacing
- Title page generated from a few fields in `thesis.tex` (same fields as the official UniBG title page), or the official UniBG PDF title page included as is
- Times text and math (`newtx`), `siunitx`, `booktabs`, `subcaption`, `cleveref`
- Headers with chapter and section, ToC, list of figures and list of tables
- IEEE bibliography style (`IEEEtran`) with BibTeX
- Italian by default, English in three lines (see below)

## Structure

```text
├── thesis.tex            # main file: thesis data and document structure
├── settings.tex          # packages, layout, headers
├── references.bib        # bibliography
├── .latexmkrc            # build settings for latexmk
├── chapters/             # introduction, chapters, conclusions, appendices
├── images/               # figures (images/chap1/, ...) and the UniBG logo (images/extra/)
└── titlepage/
    ├── titlepage.tex           # generated title page with logo
    └── frontespizio_unibg.*    # official UniBG title page (Word and PDF)
```

## Compile

```bash
latexmk thesis.tex
```

`latexmk` runs pdflatex and bibtex as many times as needed. In VS Code (LaTeX Workshop), TeXstudio and Overleaf this is the default build.

## Use

1. Fill in the thesis data at the top of `thesis.tex` (title, candidate, advisors, degree course, academic year). Leave `\CoAdvisor` empty if there is no co-advisor.
2. To use the official UniBG title page instead, fill `titlepage/frontespizio_unibg.doc` in Word, export it to `titlepage/frontespizio_unibg.pdf` and swap the two title page lines in `thesis.tex`.
3. Write the chapters in `chapters/` and add them to `thesis.tex` with `\input{chapters/...}`. Unnumbered chapters listed in the ToC (introduction, conclusions) use `\unnumberedchapter{Title}`.
4. Refer to figures, tables and chapters with `\cref{...}`, which writes "Figura 1.1", "Tabella 2.3", and so on.

## English thesis

In `settings.tex`: `babel` with `[english]`, `cleveref` with `[english, ...]`, and remove the `\sisetup{output-decimal-marker={,}}` line. Translate the labels in `titlepage/titlepage.tex` (Candidate, Advisor, ...).
