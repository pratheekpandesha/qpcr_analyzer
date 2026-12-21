# qPCR analyzer

**Plate setup and relative quantification for qPCR, in your browser.** Drop the export from the qPCR machine and get figures, values and statistics. It is a static page; your data never leave the browser.

## Features
- **Plate setup:** 96- or 384-well map. Select wells, rows or columns, then mark sample, target and biological replicate. Wells sharing all three are technical replicates.
- **Machine exports:** Excel (`.xlsx`, `.xls`, including files with several sheets) or CSV/text, with or without well annotation. Tables need a Ct/Cq column plus well, sample or target columns.
- **Two plot types:** 2^-ΔCt (to a reference gene) and 2^-ΔΔCt (to a reference gene and a control group)
- **Figures:** bars with a dot per biological replicate, SEM or SD, linear or log axis, adjustable colours, order, font size, axis limits and figure size
- **Quality checks:** flags technical replicates that disagree, and reports targets with too few usable wells as n.d.
- **Copy out** the figure (SVG), values and statistics

Click the example data button to try it.

## Method
1. ΔCt per well = Ct of the well − mean Ct of the reference gene in the same biological replicate
2. 2^-ΔCt per well (or 2^-ΔΔCt, after also subtracting the control group's mean ΔCt)
3. Technical wells are averaged to give one value per biological replicate
4. Bar = mean of the biological replicates; error bar = their SEM (or SD)

Statistics are two-sided Welch t-tests on the biological-replicate ΔCt values, Holm-adjusted within each target. Quantification assumes about 100% primer efficiency.

## Run locally
Download the folder and open `index.html`. Keep `xlsx.full.min.js` beside it.

## Third-party code
`xlsx.full.min.js` is [SheetJS](https://sheetjs.com) Community Edition 0.18.5 (Apache License 2.0), with control characters escaped; otherwise unchanged.
