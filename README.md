# Credit Card Default Prediction

## Project information

| Item | Details |
| --- | --- |
| Assignment | Assignment 1: Problem, Dataset and Preprocessing |
| Research paper title | Credit Card Default Prediction Using Intuitionistic Fuzzy Soft Set-Based Feature Selection: Problem, Dataset and Preprocessing |
| Group members | Muhammad Hassan (solo) |
| Registration number | F2023070003 |

## Dataset

This project uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository:

<https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients>

Download the original Excel file from UCI and save it as `defaul_of_credit_card_clients.xls` in the Google Drive folder configured by the notebook. The raw dataset is not included in this repository because it should be obtained from the original source rather than uploaded as a large raw-data file.

## Repository contents

| File | Purpose |
| --- | --- |
| `Problem_Dataset_Preprocessing_Submission.ipynb` | Main notebook for the problem definition, dataset analysis, preprocessing, tables, and figures. |
| `report_f2023070003.pdf` | Assignment report PDF. |
| `train_processed.csv` | Processed training split produced by the notebook. |
| `test_processed.csv` | Processed test split produced by the notebook. |

## Running the notebook

The notebook is configured for **Google Colab** and begins by mounting Google Drive. It uses the following paths by default:

```text
/content/drive/MyDrive/defaul_of_credit_card_clients.xls
/content/drive/MyDrive/outputs/
```

1. Download `default of credit card clients.xls` from the UCI link above.
2. In Google Drive, place it in `MyDrive` and name it `defaul_of_credit_card_clients.xls` to match the notebook configuration, or update the `PATH` variable in the setup cell.
3. Open `Problem_Dataset_Preprocessing_Submission.ipynb` in Google Colab.
4. Run the setup cell. It installs `xlrd` and asks permission to mount Google Drive.
5. Run all cells from top to bottom: **Runtime → Run all**.
6. The notebook writes generated figures, tables, run metadata, and recreated processed CSV files under `MyDrive/outputs/`.

The notebook uses a stratified 80/20 train/test split with random seed `42`. It applies preprocessing learned from the training data only, including amount capping and scaling, before writing the processed train and test data.

## Environment

The notebook uses the Python 3 kernel. Use a current Python 3 release compatible with the listed packages; Google Colab’s default Python environment is the intended runtime.

Required libraries:

```text
xlrd
numpy
pandas
matplotlib
seaborn
scikit-learn
IPython
```

The notebook records the installed versions of Python, NumPy, pandas, Matplotlib, Seaborn, and scikit-learn during execution. It also uses Google Colab’s `google.colab` package for Drive mounting.

## Required deliverables

- A report PDF named `A1_GroupNo_Title.pdf`. The submitted report currently present is `report_f2023070003.pdf`; rename or export it to the required naming format before final submission if required by the instructor.
- A Jupyter notebook that runs from top to bottom without errors and generates every figure and table used in the report. The notebook headings follow the report sections, including Dataset, Exploratory Data Analysis, and Preprocessing Methodology.
- Processed data files, `train_processed.csv` and `test_processed.csv`, or a script/notebook that recreates them. Both CSV files are included, and the notebook reproduces the preprocessing pipeline.
- A dataset link to the original UCI source. Large raw datasets are intentionally not uploaded to this repository.

## Reproducibility notes

Run the notebook from the first cell in a fresh Colab runtime after placing the raw UCI Excel file at the configured path. This ensures that the reported tables, figures, outputs, and processed datasets are generated consistently.
