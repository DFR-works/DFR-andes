# First-year advances, conditional life rents and pension totals in the Vilcabamba instruments of 1565--1570

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `vilcabamba-rents.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `verification.txt`: Deterministic exact-arithmetic verification script and recorded output.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=vilcabamba-rents manuscript.tex
bibtex vilcabamba-rents
pdflatex -jobname=vilcabamba-rents manuscript.tex
pdflatex -jobname=vilcabamba-rents manuscript.tex
```

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
