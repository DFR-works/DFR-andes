# Accounting stages, Gregorian chronology, and a base-8 settlement residual in the Pomata-Potosi dossier (1618-1626)

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `pomata-potosi.pdf`: compiled manuscript.
- `verify.py`: deterministic Python verification script (standard library only: `datetime` and `fractions.Fraction`).
- `verification.txt`: recorded output of `verify.py`.
- `SHA256SUMS`: SHA-256 checksums for all release files.

## Reproducing

```bash
python3 verify.py
```
