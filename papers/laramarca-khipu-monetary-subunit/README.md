# A documented monetary subunit on a modern Andean khipu and source-critical separation of the 1946 and 1948 Laramarca cattle specimens

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `laramarca.pdf`: compiled manuscript.
- `verify.py`: deterministic Python verification script (standard library only, exact `Fraction` arithmetic).
- `verification.txt`: recorded output of `verify.py`.
- `SHA256SUMS`: SHA-256 checksums for all release files.

## Reproducing

```bash
python3 verify.py
```
