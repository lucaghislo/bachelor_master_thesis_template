# LaTeX Thesis Template 🎓

A clean, structured, and ready-to-use LaTeX template for Bachelor's and Master's degree theses. 

This template was originally designed with the **Università degli Studi di Bergamo (UniBg)** in mind (as it includes an external PDF title page insertion), but it is easily adaptable to any university or institution.

## 🌟 Features

- **Standard Document Class**: Uses the `report` class (12pt, A4 paper).
- **Two-Sided Printing**: Configured with `twoside` and `openright` for professional double-sided printing.
- **Customizable Settings**: All packages, geometry (margins), formatting, and fancy headers are neatly separated in a `settings.tex` file.
- **Pre-configured Bibliography**: Uses BibTeX with the `ieeetr` style.
- **Modular Structure**: Chapters and references are kept in separate files for clean code management.
- **Language**: Pre-configured for Italian (`babel`), but can be easily switched to English or any other language.

## 📂 Project Structure

```text
├── thesis.tex               # The main LaTeX document to compile
├── settings.tex             # Preamble, loaded packages, and custom styles
├── references.bib           # BibTeX database for your bibliography
├── chapters/                # Folder containing your thesis chapters
│   ├── introduction.tex     # Introduction file
│   └── chapter1.tex         # Chapter 1 file
└── titlepage/               # Folder for the university title page
    └── frontespizio_unibg.pdf # Pre-compiled title page (to be replaced with yours)
