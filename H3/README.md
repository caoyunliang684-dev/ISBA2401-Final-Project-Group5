# H3 Final Analysis — Simple Paired-Test Revision

Submission revision prepared November 30, 2026. This version replaces the earlier permutation-test analysis with descriptive correlations and one basic paired gender-level t-test.

## Read or run

Read [the final notebook](H3_Final_English.ipynb) on GitHub, or download [the complete final package](H3_Final_Submission.zip). Extract the ZIP and open `H3_Final_English.html` for the executed report. To edit or rerun, open `H3_Final_English.ipynb` in Jupyter through Anaconda Navigator, keep the included `data` folder beside it, and run all cells from top to bottom. The package includes all three data files. [The correlation table](H3_Correlation_Summary.csv) and [paired-test result](H3_Paired_Test_Summary.csv) are also available separately.

The notebook directly imports pandas and matplotlib.pyplot only. Jupyter and the openpyxl dependency used by pandas for Excel are needed. No new library or installation is required for the test.

## Simple significance test

Section 8B adds one two-sided paired t-test for the latest period, 2020–2022. Each country supplies a female and male food insecurity estimate. Subtract male from female, then divide the mean difference by its standard error. There are 141 pairs, mean gap 2.029 percentage points, t=6.846 and df=140.

The NIST table gives 1.984 at df=100 for a two-sided 5% test. This is a slightly conservative cutoff for df=140. The notebook checks df>=100 before using the cutoff. Since 6.846 exceeds 1.984, it rejects the zero-mean-gap null at the 5% level under the stated assumptions. It reports a table-based decision, not an exact p-value. No permutations or Holm correction are used.

This test addresses the instructor's request for a paired gender comparison for one period. It does not test whether inflation is more strongly associated with women's food insecurity, or test every period/income subgroup. The inflation correlations and country influence checks remain descriptive. A larger average female food insecurity level does not establish a larger inflation response.

## Course scope and interpretation

Module 6, slide 16, demonstrates pandas .corr(). The paired t-test is a basic extension added in response to instructor feedback; it was not confirmed as taught in the lecture slides reviewed. It uses ordinary arithmetic and pandas mean, standard deviation and count. Review of course scope was based on the syllabus and Modules 6–7 slides; course notebook downloads were unavailable.

There is one focused significance test in this revision. The latest period was selected during revision after previous exploration, not preregistered. Omitting multiple-testing correction does not erase that exploratory history. No extra subgroup significance claims are made.

The t-reference assumes independent country differences and an adequate sampling approximation for their mean. Nonrandom country coverage, shared shocks and unpropagated survey uncertainty limit inference. Countries are equally weighted; this is not a population-weighted global gender gap. No causal effect is identified, and the original income-adjusted fixed-effects model remains unimplemented.

## What is preserved

The three data snapshots, inflation definition, matched samples, four-row correlation table, influence checks and all three charts are unchanged. Section 7 wording, Section 8 explanations, the introduction and final findings are updated to distinguish the descriptive inflation analysis from the paired gender-level test. The full notebook was rerun successfully.

## Sources

- [NIST: analysis of paired observations](https://www.itl.nist.gov/div898/handbook/prc/section3/prc311.htm)
- [NIST: Student t critical values](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3672.htm)
- [Course Module 6: Data Visualization](https://camino.instructure.com/courses/122278/files/11733610?module_item_id=2725026)
- [Course Module 7: Machine Learning](https://camino.instructure.com/courses/122278/files/11808153?module_item_id=2729325)
- [Course syllabus](https://camino.instructure.com/courses/122278/assignments/syllabus)
- [FAOSTAT Consumer Price Indices](https://www.fao.org/faostat/en/#data/CP)

The data folder contains the supplied FAOSTAT Food Security CSV, historical World Bank income classification workbook, and original FAOSTAT CPI CSV renamed Food_CPI.csv. The 50% sensitivity threshold is a three-year average annual food inflation cutoff, not a technical definition of hyperinflation. No course slides or feedback documents are bundled.

## Earlier version

The [initial findings notebook](H3_Initial_Findings_English.ipynb) and [initial data package](H3_Initial_Findings_English.zip) remain available for reference. Git history retains previous final revisions.
