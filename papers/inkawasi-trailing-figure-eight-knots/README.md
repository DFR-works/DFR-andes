# Trailing figure-eight knots in the Inkawasi khipus and exact limits of arithmetic identification

Standalone source and verification archive for the accompanying manuscript.

## Contents

- `manuscript.tex`, `author.tex`, `references.bib`: LaTeX source (compiles with `pdflatex` and `bibtex` using Computer Modern and MSBM fonts).
- `ink-frac.pdf`: compiled manuscript.
- `verify.py`: deterministic Python verification script (replays corpus manifest reconciliation, all seven prespecified measures T1--T7, Holm corrections, 12,099 layout equations, UR270 summary checks, Theorem 1, Proposition 1, and Appendix A Theorems/Propositions).
- `data/`: object partition, layout equations, expected summary values, and UR270 summary counts (zero sealed holdouts and zero raw UR270 knot rows).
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
