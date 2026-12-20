# Fiscal classification, census frames and labor-accounting scope in sixteenth-century Chucuito

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `chucuito.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `verification.txt`, `audit_summary.json`: Deterministic exact-arithmetic verification script, recorded output, and machine-readable audit summary.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=chucuito manuscript.tex
bibtex chucuito
pdflatex -jobname=chucuito manuscript.tex
pdflatex -jobname=chucuito manuscript.tex
```
