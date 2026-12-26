# SPLIT LAYOUT (read first)

This repository is the documentation part of apa7x (LatexApaSevenTemplate), split from the single
repository into three siblings (no history, no nesting):

- `src_LatexApaSevenTemplate`  : `tex/` (class, packages, language files, Lua checks), `latexmkrc`, `templates/`
  (the eight starters), `Makefile`, `LICENSE`, `packaging/` (PKGBUILD, apa7x-new-paper), `scripts/`
  (build.sh, build-package.sh, new-paper.sh, apax-bib-lint.py).
- `doc_LatexApaSevenTemplate`  : this repository: `README.md`, `AGENTS.md`, `CLAUDE.md`, `ROADMAP.tex`,
  `CHANGELOG.tex`, `docs/`, `documentationApa/`, `tasks/`, `packaging/arch/README.tex`, `scripts/roadmap_status.py`.
- `test_LatexApaSevenTemplate` : `tests/`, `examples/`, `.chktexrc`, `.github/`, `scripts/` (check_*.py, ci.sh), CMakeLists.txt.

Old path in the single repository -> new location: `tex/ templates/ latexmkrc Makefile LICENSE packaging/ scripts/build*.sh
scripts/new-paper.sh scripts/apax-bib-lint.py` -> src_ ; `tests/ examples/ .github/ .chktexrc scripts/check_*.py scripts/ci.sh`
-> test_ ; everything else (`docs/ documentationApa/ tasks/ *.md *.tex` of the root) -> here.

The commands written below (`make test`, `make lint`, `scripts/ci.sh`, `latexmk` in `documentationApa/`) assume the old
single tree. To run them, use the ctest of `test_LatexApaSevenTemplate`, which assembles the three repositories into one
working tree (`<build>/stage`) and runs the original commands there:
`cmake -S test_LatexApaSevenTemplate -B build && ctest --test-dir build`.
To compile the manual by hand, work in such a stage (the class must be reachable as `../tex` from `documentationApa/`).

---

# apa7x

A LuaLaTeX class for papers in APA 7th edition style, in English and Spanish. Four modes: student paper
(`stu`), professional manuscript (`man`), journal-style two columns (`jou`) and long documents with
chapters (`long`: theses, dissertations, reports). Tagged (accessible) PDF is on by default.

## Requirements

- TeX Live 2026 or newer with `lualatex` (no pdfLaTeX or XeLaTeX)
- `biber` and `latexmk`
- TeX Gyre Termes (comes with TeX Live; it replaces Times New Roman)

## Quickstart

```sh
scripts/new-paper.sh stu en ~/papers/my-paper
cd ~/papers/my-paper
latexmk
```

The PDF is `build/main.pdf`. Modes: `stu`, `man`, `jou`, `long`; languages: `en`, `es`.
Edit `main.tex` (its comments say what to write where) and replace the sample entries in `refs.bib`.

To use the class without the repository path, install it into your `TEXMFHOME` with `make install`
(`make uninstall` removes it; `make dist` writes a zip to `build/dist/`).

On Arch Linux, build a pacman package with one command (commit and push first; it builds the pushed state):
`scripts/build-package.sh` (or `make package`) writes `dist/arch/apa7x-git-*.pkg.tar.zst`, then
`sudo pacman -U dist/arch/apa7x-git-*.pkg.tar.zst` installs it (`scripts/build-package.sh --install` does both).
It installs the class into TeX Live, the starters into `/usr/share/apa7x/templates` and a helper
`apa7x-new-paper <mode> <lang> <folder>`.

## Documentation

All documentation is plain `.tex`, written to be read as source.

- [`docs/usage.tex`](docs/usage.tex): user guide (start, options, tables, figures, long mode, troubleshooting, Spanish quickstart)
- [`docs/citations.tex`](docs/citations.tex): citation guide with code and output for each case
- [`docs/ai-guide.tex`](docs/ai-guide.tex): guide for AI assistants that write papers with the class
- [`docs/known-issues.tex`](docs/known-issues.tex): known limits
- [`ROADMAP.tex`](ROADMAP.tex), [`AGENTS.md`](AGENTS.md): project plan and rules for contributors

## License

AGPL-3.0-or-later.
