# Evidence for cross-record aggregation in the Inkawasi khipus

DFR · Independent Research

This package verifies (1) the selected UR270/UR278 pendant and subsidiary comparison, edition sensitivity and whole-branch restrictions; (2) the conditional UR268/UR269 terminal-account objection; (3) the status of the separately selected UR257/UR268 grand total. No claim recovers the economic meaning or copy direction. In section 5 only, the selected UR268 sum includes p97s1 and p104 despite their broken terminations. The script checks those flags. The 98,718 match requires the selected rows and q = 1/2. The study uses catalogued values rather than fresh physical readings.

## Reproduce
- Use Python 3.11+ with openpyxl 3.1.5. Run `python3 verify.py`. This obtains exactly five object-specific public Khipu Field Guide workbooks (no corpus), verifies their SHA-256 and compares the output against the supplied expected result. If already supplied locally under the recorded original filenames, the same script checks them without downloading.
- The workbooks are not redistributed. See the article for data credit and the individual source pages. The script deliberately stops on any changed workbook rather than silently accepting edited source values.
- `replay.py` defines the previously selected row mapping, inclusion mask, affine support bound, and assignment costs. `controls.py` evaluates exact subsidiary-label nulls and the larger same-size block-search control. `versions.py` interprets the indicated knot reading alternatives and runs the terminal test. Counts are exact for the stated models; the null calculations do not correct for choosing the objects or the historical model.
- For the PDF run `sh build.sh` with pdfLaTeX (TeX Live 2025, pdfTeX 1.40.26 used for byte verification). The standalone PDF does not require network access to compile. In the delivery directory use `sha256sum -c SHA256SUMS.txt`.

Cite: DFR. “Evidence for cross-record aggregation in the Inkawasi khipus.”

