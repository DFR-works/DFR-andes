# Aggregate agreement and internal discrepancy in colonial Andean fiscal and labor registers

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `register-arithmetic-bundle.pdf`: compiled manuscript.
- `verify.py`: unified deterministic Python verification script covering La Paz and Huamanga sequence preservation and subset-sum enumeration, the Arecaxa/Camata crosswalk and component audit, and the 1610 Potosi mita offsetting-residual audit.
- `data/sources.csv`: normalized La Paz and Huamanga alignment table with source locators.
- `verification.txt`: recorded output of `verify.py`.
- `SHA256SUMS`: SHA-256 checksums for all release files.

## Reproducing

```bash
python3 verify.py
```
