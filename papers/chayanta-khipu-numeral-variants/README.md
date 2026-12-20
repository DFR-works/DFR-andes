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

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
