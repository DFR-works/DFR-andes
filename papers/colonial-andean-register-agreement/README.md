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

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
