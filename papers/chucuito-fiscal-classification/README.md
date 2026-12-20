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

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
