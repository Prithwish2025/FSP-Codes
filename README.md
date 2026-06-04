
# FSP Machine Learing

This folder contains a set of Jupyter notebooks demonstrating common data-preprocessing tasks and simple examples using pandas and scikit-learn.

**Notebooks and purpose:**
- `1st Question.ipynb`: Missing-value handling and imputation (mean, median, dropna).
- `2nd Question.ipynb`: Detecting and removing duplicate rows.
- `3rd Question.ipynb`: Min-Max normalization using `MinMaxScaler`.
- `4th Question.ipynb`: Z-score scaling using `StandardScaler`.
- `5th Question.ipynb`: Outlier detection using `scipy.stats.zscore`.
- `6th Question.ipynb`: Label encoding categorical `Color` values.
- `7th Question.ipynb`: Label encoding categorical `City` values.
- `8th Question.ipynb`: Standard scaling applied to numeric columns (Age/Salary).
- `9th Question.ipynb`: Comparison of `StandardScaler` and `MinMaxScaler` on `Salary`.
- `10th Question.ipynb`: Data type conversion example (string to `int` for `Age`).

**Prerequisites**
- Python 3.8+.
- Install required packages:

```
pip install pandas numpy scikit-learn scipy jupyter
```

**How to run**
- Open this folder in VS Code or run `jupyter notebook` in the folder root and open any notebook.
- Make sure the selected kernel has the packages listed above.