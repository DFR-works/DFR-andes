# Checking numeral variants in the 1568 Chayanta khipu testimony against the liquidation of accounts

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `chy-num.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `verification.txt`, `audit_summary.json`: Deterministic exact-arithmetic verification script, recorded output, and machine-readable summary.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=chy-num manuscript.tex
bibtex chy-num
pdflatex -jobname=chy-num manuscript.tex
pdflatex -jobname=chy-num manuscript.tex
```
