# Indigenous communal land, payment instruments and restitution debt in Bolivia (1866-1907)

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `bol-restitution.pdf`: compiled manuscript.
- `verify.py`: deterministic Python verification script (standard library only, exact `Fraction` arithmetic).
- `data/tables.json`: transcribed figures from the 1900 Bolivian Census (vol. II, p. XLVIII) and Lora (1899, p. 16).
- `verification.txt`: recorded output of `verify.py`.
- `SHA256SUMS`: SHA-256 checksums for all release files.

## Reproducing

```bash
python3 verify.py
```

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
