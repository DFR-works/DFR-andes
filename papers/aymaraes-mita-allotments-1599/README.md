# Service recipients, labor allotments and December payroll counts in the 1599 Aymaraes mining books

Distinct companion note to `aymaraes-mining-payrolls-1599`.

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `aymaraes-mita-allotments.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `verification.txt`: Deterministic exact-arithmetic verification script and recorded output.
- `SHA256SUMS`: SHA-256 checksums of all source and verification files.

## Reproduction
```bash
python3 verify.py
pdflatex -jobname=aymaraes-mita-allotments manuscript.tex
bibtex aymaraes-mita-allotments
pdflatex -jobname=aymaraes-mita-allotments manuscript.tex
pdflatex -jobname=aymaraes-mita-allotments manuscript.tex
```

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
