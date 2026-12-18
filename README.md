<h1 align="center">Tau-class</h1>

<p align="center">
  <b>A modern LaTeX2e class for research articles, lab reports and academic documentation.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LaTeX-LaTeX2e-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX">
  <img src="https://img.shields.io/badge/Version-2.6.0-orange?style=for-the-badge" alt="Version 2.6.0">
  <img src="https://img.shields.io/badge/Compiler-pdfLaTeX-brightgreen?style=for-the-badge" alt="pdfLaTeX">
  <img src="https://img.shields.io/badge/Fonts-STIX2%20%26%20Fira%20Sans-002F6C?style=for-the-badge" alt="STIX2 and Fira Sans">
  <img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue?style=for-the-badge" alt="License CC BY 4.0">
</p>

## Features

- **Clean layout:** title block, authors and abstract, generated automatically.
- **Typography:** STIX2 body, Fira Sans headings, Fira Mono code.
- **Custom environments:** notes and info blocks with rounded borders.
- **Code:** syntax colors for MATLAB, C, C++, TeX and more.
- **Cross-references:** hyperlinked figures, tables, code and equations.
- **Multilingual:** labels translated automatically, Spanish included.
- **Portable:** everything lives in one folder.
- **Editors:** works on Overleaf and TeXstudio.

## Installation

1. Download this repository, or clone it:
   ```bash
   git clone https://github.com/MemoJimenez/Tau-class.git
   ```
2. Keep the `tau-class/` folder next to your document, so the structure looks like this:
   ```text
   your-project/
   |-- main.tex
   |-- tau.bib
   `-- tau-class/
       |-- tau.cls
       |-- tauenvs.sty
       `-- taubabel.sty
   ```
3. Start from the included `main.tex` sample, which shows how to load the class and use its commands.
4. Compile with **pdfLaTeX**. On Overleaf, upload the `tau-class` folder together with your project.

> **Note:** Make sure all the packages used by the class are installed. Missing or incorrectly installed packages are the most common cause of compilation errors. Feel free to customize the template, just make sure to install those fonts and/or packages before compiling.

## Main Commands

| Command | Purpose |
|---|---|
| `\doctype{}` | Adds a small label above the title, such as *Lab Report* or *Research Article*. |
| `\docinfo{}` | Adds an information block at the bottom of the first column. Works with `\thanks{}`. |
| `\taustart{}` | Adds a decorative lettrine to the first paragraph. |
| `\tableofcontents` | Enables the customized table of contents, which is disabled by default. |
| `\figref{}` | Hyperlinked figure references. |
| `\tabref{}` | Hyperlinked table references. |
| `\coderef{}` | Hyperlinked code listing references. |
| `\equref{}` | Hyperlinked equation references. |
| `\tabletext{}` | Adds a clean note below a table. |

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may adapt, share and distribute it, as long as you give appropriate credit to the original author.

If you use Tau-class in your document, a sentence such as *"This [document type] was typeset in LaTeX with the tau class"* is a great way to acknowledge it.

## Support and Contact

Coffee keeps the author awake and helps create better LaTeX templates. If you enjoy the class, you can support the work on [PayPal](https://www.paypal.me/GuillermoJimeenez).

Found a bug or have an idea for a new feature? Open an [issue](https://github.com/MemoJimenez/Tau-class/issues) or reach out:

<table>
  <tr>
    <td align="center" valign="top">
      <img src="https://github.com/MemoJimenez.png" width="180" alt="Guillermo Jimenez" style="border-radius:50%">
    </td>
    <td valign="middle">
      <b>Guillermo Jimenez, BSc</b><br><br>
      <b>Instagram:</b> <a href="https://www.instagram.com/memo.notess">@memo.notess</a><br>
      <b>Email:</b> <a href="mailto:memo.notess1@gmail.com">memo.notess1@gmail.com</a><br>
      <b>Website:</b> <a href="https://memonotess1.wixsite.com/memonotess">memonotess1.wixsite.com/memonotess</a>
    </td>
  </tr>
</table>

## More Work

Liked Tau-class? Check out **rho-class**, made for complex research articles:
[Overleaf template](https://www.overleaf.com/latex/templates/rho-class-research-article-template/bpgjxjjqhtfy)

<p align="center">
  <br>
  <b>Enjoy writing with Tau-class!</b>
</p>
