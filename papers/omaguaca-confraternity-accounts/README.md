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

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
