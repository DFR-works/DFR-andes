# Museum accession numbers displaced by one row in the Open Khipu Repository database

## Contents
- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source and BibTeX bibliography.
- `paper.pdf`: Compiled manuscript (pdfTeX, CM/MSBM fonts).
- `verify.py`, `data/tables.json`, `verification.txt`: Deterministic verification script, source tables, and recorded output.
- `SHA256SUMS.txt`: SHA-256 checksums of all release artifacts.

## Reproduction
Verify the bundled tables and Puruchuco UR067 index-shift check:
```bash
python3 verify.py
```

To rebuild `data/tables.json` directly from the four public upstream source files (`khipu.db` from OKR release 2.1.0, `khipu_2021.db` from OKR release 1.0.0, `okr-kh-numbers.csv`, and `renaming_README.md` from the renaming repository) placed in a directory `DIR`, verifying every git blob SHA-1 hash and every reconstructed row before running all checks (failing immediately with a nonzero exit code on any hash or table mismatch):
```bash
python3 verify.py --rebuild DIR
```

To recompile the PDF:
```bash
pdflatex -jobname=paper manuscript.tex
bibtex paper
pdflatex -jobname=paper manuscript.tex
pdflatex -jobname=paper manuscript.tex
```

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
