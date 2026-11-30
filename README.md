# ISBA2401-Final-Project-Group5
Final project for ISBA 2401 - Data Analytics with Python Group 5

## Read and run the H3 final analysis

The [H3 final notebook](H3/H3_Final_English.ipynb) studies food inflation and gender differences in food insecurity using pandas and matplotlib.pyplot. It includes descriptive inflation correlations, extreme-inflation sensitivity checks, one paired gender-level t-test for 2020–2022, gender comparisons, and the final discussion. The paired test concerns food insecurity levels; it does not establish a stronger female inflation response.

Download [the complete H3 final package](H3/H3_Final_Submission.zip), extract it, and open `H3_Final_English.html` to read the executed report. To rerun it, open `H3_Final_English.ipynb` in Jupyter through Anaconda Navigator, keep the included `data` folder beside it, and run all cells. See [H3/README.md](H3/README.md) for the findings and details.

## Run the H2 notebook

Clone this repository with GitHub Desktop to download the full datasets, including the large Food Balance Sheets CSV. For a command-line clone, install Git LFS and run the following commands.

```sh
git lfs install
git clone https://github.com/caoyunliang684-dev/ISBA2401-Final-Project-Group5.git
cd ISBA2401-Final-Project-Group5
```

The complete H2 analysis is [H2_Analysis.ipynb](H2/H2_Analysis.ipynb), in [H2/](H2/) with its datasets. It has four parts: data preparation, group comparisons with t-tests, regression models, and the conclusion and so-what. From the repository root, run the following commands.

```sh
cd H2
python -m pip install jupyterlab pandas matplotlib openpyxl scipy statsmodels
python -m jupyterlab H2_Analysis.ipynb
```

The notebook reads the Food Security and Food Balance Sheets datasets and the OGHIST income classification workbook.
