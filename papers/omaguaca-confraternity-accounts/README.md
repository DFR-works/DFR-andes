# Stewards' balances and table arithmetic in the accounts of the Benditas Animas confraternity, Omaguaca, 1666--1701

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `colonial-credit.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `data/tables.json`, `verification.txt`: Deterministic verification script, source tables, and recorded output.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=colonial-credit manuscript.tex
bibtex colonial-credit
pdflatex -jobname=colonial-credit manuscript.tex
pdflatex -jobname=colonial-credit manuscript.tex
```
