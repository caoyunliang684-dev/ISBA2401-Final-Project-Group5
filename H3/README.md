# H3 Final Analysis

Final course-scope revision prepared November 30, 2026.

## Open and run

View [the final English notebook](H3_Final_English.ipynb) on GitHub. Download [the complete final package](H3_Final_Submission.zip), extract it, and open H3_Final_English.html to read the executed report in a browser. The ZIP contains the notebook, HTML report, and all three data files. To rerun the analysis, open H3_Final_English.ipynb in Jupyter through Anaconda Navigator. Keep the data folder beside the notebook and run all cells from top to bottom. The 9,999-permutation tests may take around a minute depending on the computer.

The notebook directly imports pandas and matplotlib.pyplot only. Jupyter and the openpyxl dependency used by pandas for Excel must be installed in the chosen environment. The original source snapshots are included.

## Changes requested by the team

- Condensed the earlier 19-chapter notebook into 10 sections, with four preparation sections.
- Added the above-50% country-period sensitivity rule and explicit counts of excluded periods and adjacent comparisons.
- Added labelled full-range and zoomed scatter plots, plus leave-one-country-out diagnostics.
- Added gender-highlighted income-group bars with food insecurity labels, percentages and country counts.
- Added transition-specific permutation significance tests and Holm adjustment across 12 tests.
- Added final findings, practical implications and explicit limitations.

## Main finding

The later-transition full-sample association for women meets the adjusted 5% significance threshold (p=0.0384). The direct gender-difference test does not (p=0.3360). No restricted-sample test is significant. Lebanon is particularly influential. The analysis provides limited, sensitivity-dependent support for a positive association and no robust evidence of a stronger female association.

The 50% cutoff refers to three-year average annual food inflation. It is an exploratory diagnostic and does not define technical hyperinflation. This course-scope analysis does not implement the original proposal's income-adjusted fixed-effects model.

## Sources

The data folder contains the supplied FAOSTAT Food Security CSV, World Bank historical income classification workbook, and the original FAOSTAT Consumer Price Indices CSV renamed Food_CPI.csv. The source snapshots are unchanged from the initial version.

FAOSTAT CPI source https://www.fao.org/faostat/en/#data/CP

Permutation-test reference https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html

## Earlier version

The [initial findings notebook](H3_Initial_Findings_English.ipynb) and [initial data package](H3_Initial_Findings_English.zip) remain available for reference. Use the final version above for submission.
