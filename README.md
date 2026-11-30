# Exploratory Data Analysis on Visa Dataset

This repository contains a series of Jupyter notebooks that demonstrate exploratory data analysis (EDA) techniques using the visa application dataset.

The notebooks progress from basic pandas operations to categorical and numerical analysis, multivariate visualization, encoding, feature scaling, and missing-value treatment.

## Notebook Guide

| Notebook | Topics covered |
| --- | --- |
| `EDA_session_1.ipynb` | Data loading, DataFrame structure, columns, data types, indexing, and slicing |
| `EDA_session_2_categorical_columns_analysis.ipynb` | Categorical columns, frequency tables, bar charts, pie charts, and filtering |
| `EDA_Session_3_numerical_columns.ipynb` | Numerical summaries, distributions, quartiles, standard deviation, outliers, and capping |
| `EDA_SESSION_4_Bivariate_Multivariate_analysis.ipynb` | Categorical and numerical relationships, grouped analysis, scatter plots, and correlation |
| `EDA_Session_5_Encoding.ipynb` | Label encoding and categorical-to-numerical conversion |
| `EDA_Session_6_Scaling.ipynb` | Standardization and normalization |
| `EDA_session_7_Missing_value.ipynb` | Missing-value detection and imputation techniques |

## Dataset

The notebooks read `Visadataset.csv`, commonly referred to as the visa dataset, through a local absolute path:

```python
pd.read_csv(r"C:\Naresh IT\Data_files\Visadataset.csv")
```

To run the notebooks on another machine, download or place `Visadataset.csv` locally and update the file path in the first data-loading cell of each notebook.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Tilakkale/exploratory_data_analysis-on-visa_dataset.git
cd exploratory_data_analysis-on-visa_dataset
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

- Windows:

  ```bash
  .venv\Scripts\activate
  ```

- Linux or macOS:

  ```bash
  source .venv/bin/activate
  ```

### 3. Install the required libraries

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks in sequence from Session 1 through Session 7.

## Main Libraries

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`

## Example Topics

- Data types and DataFrame operations
- Categorical frequency and relative frequency analysis
- Numerical summary statistics
- Outlier detection and capping
- Contingency tables and grouped comparisons
- Correlation analysis
- Label encoding
- Standardization and normalization
- Random, forward, backward, and model-based missing-value handling
