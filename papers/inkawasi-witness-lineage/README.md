# Witness lineage, disputed cord readings and conditional cross-record limits in the Inkawasi khipus

Standalone source-critical follow-up note citing `doi:10.5281/zenodo.25204834`.

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `ink-admin.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `verification.txt`, `audit_summary.json`: Self-contained exact verification script, recorded output, and machine-readable summary.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=ink-admin manuscript.tex
bibtex ink-admin
pdflatex -jobname=ink-admin manuscript.tex
pdflatex -jobname=ink-admin manuscript.tex
```
