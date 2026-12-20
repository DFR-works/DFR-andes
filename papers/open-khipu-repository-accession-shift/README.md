# Museum accession numbers displaced by one row in the Open Khipu Repository database

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `okr-data-quality.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `data/tables.json`, `verification.txt`: Deterministic verification script, source tables, and recorded output.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=okr-data-quality manuscript.tex
bibtex okr-data-quality
pdflatex -jobname=okr-data-quality manuscript.tex
pdflatex -jobname=okr-data-quality manuscript.tex
```
