# Copied counts, tariff identities, variable tributary multipliers and silver-series discrepancies in Carangas and Arica, 1750--1877

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `fiscal-demog.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `data/tables.json`, `verification.txt`: Deterministic verification script, source tables, and recorded output.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=fiscal-demog manuscript.tex
bibtex fiscal-demog
pdflatex -jobname=fiscal-demog manuscript.tex
pdflatex -jobname=fiscal-demog manuscript.tex
```
