# Trailing figure-eight knots in the Inkawasi khipus and exact limits of arithmetic identification

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `ink-frac.pdf`: compiled manuscript.
- `verify.py`: deterministic Python verification script (replays corpus manifest reconciliation, all seven prespecified measures T1--T7, Holm corrections, 12,099 layout equations, UR270 summary checks, Theorem 1, Proposition 1, and Appendix A Theorems/Propositions). It also reruns the T1 object-level and T2 broader sensitivity checks and the equation-level balance counts, exits with status 1 on any failed check or database hash mismatch, and invokes `regional_verify.py` on the same database.
- `regional_verify.py`: regional prevalence replay extracted from the upstream regional validation script. It reconstructs from the database the 599-object permitted corpus, the 571 clean positive-valued objects, the 126 depositional clusters, the CR1 regressions, the 5,000-draw cluster bootstrap, the recorder dissociation, and the reconciliation of the regional count 571 with the 574 objects of the 601-object extended-exclusion set that have a readable cord.
- `data/`: object partition, layout equations, expected summary values (728), and UR270 summary counts (zero sealed holdouts and zero raw UR270 knot rows).
- `verification.txt`: recorded output of `verify.py`.
- `SHA256SUMS`: SHA-256 checksums for all release files.

## Reproducing

Run the standalone algebraic and Appendix A checks without the external database:

```bash
python3 verify.py --algebra-only
```

To replay the full Open Khipu Repository corpus audit, supply the MIT-licensed Open Khipu Repository SQLite database (`khipu.db`, commit `4039ca51`, SHA-256 `607913034a0f478c5c792025d0c3cab8a9a8f05223ed6bc9c2990122a8c1c4db`):

```bash
python3 verify.py /path/to/khipu.db
```

The regional replay can also be run on its own:

```bash
python3 regional_verify.py /path/to/khipu.db
```

## AI use disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
