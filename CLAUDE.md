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

@AGENTS.md
