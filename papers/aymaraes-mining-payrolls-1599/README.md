# Wages after death in two Aymaraes mining payrolls, 1599

DFR · Independent Research

The article distinguishes recorded payments to named kin from account postings in Biblioteca Nacional del Perú A-247 and A-242. It does not determine ultimate receipt. The source is the Maldonado Pimentel and Estacio Tamayo printed edition (2012), not a fresh transcription of original folios.

## Reproduce

1. Extract the source archive. Run `python3 verify.py` (standard library only). It independently sums the row classifications, checks the group totals and variant exclusion, and verifies the two simple claimant cases. It does not classify the underlying Spanish text automatically.
2. For source verification, consult the public [digitized edition](https://www.acdeaperu.com/images/Biblioteca/08%20Las%20Primeras%20mitas.pdf), using printed pages. In each page, locate entries that explicitly record death in the prose; the one-based ordinal in the CSV is the order of those entries on that page. The small CSV records derived classifications, not a continuous transcription.
3. Run `sh build.sh` with pdfLaTeX and the packages specified in the source (TeX Live 2025). For byte comparison use the same toolchain and keep the source basename. Check the file hashes using `sha256sum -c SHA256SUMS.txt` in the delivery folder.

Cite: DFR. “Wages after death in two Aymaraes mining payrolls, 1599.”

