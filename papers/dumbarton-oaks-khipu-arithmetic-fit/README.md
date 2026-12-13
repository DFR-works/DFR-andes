# When arithmetic fit fails to predict: Evidence from a Dumbarton Oaks khipu

DFR · Independent Research

The article compares two arithmetic predictions for marked pendants in one recorded object. It does not claim prospective recovery or identify an original register.

Run `python3 verify.py` with Python 3 and openpyxl 3.1.5. This reads only the individual public KH0674 workbook; you may also pass the workbook path as the sole argument. The script pins the SHA-256 and checks counts, score ordering, feasibility and exact role-conditioned nulls. It deliberately fails if the catalogue bytes change. The source is credited and linked in the manuscript; neither its workbook nor its recording sheets are reproduced here.

The [recording sheets](https://raw.githubusercontent.com/khipulab/open-khipu-repository/1b9c8661f277c3764c7e3ec9935eeac3fbbe5970/data/KH0674_0675/PC.WBC.2016.072.pdf) give the root value on p. 16 and the group totals on PDF p. 41. They share the workbook’s recording lineage. The calculation can be reproduced from the workbook alone.

## Appendix A. Testing allocation rules in Andean accounting records

The pairing of UR271 and JC017 is hypothetical. Run `python3 allocation/verify.py` with Python 3, openpyxl 3.1.5 and Node.js. The script checks the SHA-256 hashes of KH0508.xlsx and KH0624.xlsx, reconstructs the three scopes and calls allocation/design.js to test the minimum designs. Original workbooks may be placed in the allocation directory before running. Neither proposed test totals nor the pairing establish a historical link between the objects.

## Build and checksums

Run `sh build.sh` with TeX Live 2025, pdfTeX 1.40.26 for byte comparison. Run `sha256sum -c SHA256SUMS.txt` in the delivery folder.

Cite: DFR. “When arithmetic fit fails to predict: Evidence from a Dumbarton Oaks khipu.”

