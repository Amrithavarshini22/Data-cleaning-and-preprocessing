# Task 1: Data Cleaning & Preprocessing

**Internship:** Data Analyst Internship (Elevate Labs)
**Tools:** Python, Pandas, NumPy, Jupyter Notebook

## Objective
Clean a raw customer dataset containing missing values, duplicates and inconsistent formats.

## Files
- `data/raw_customer_data.csv`: raw dataset (1,055 rows, 10 columns)
- `data/cleaned_customer_data.csv`: cleaned dataset (1,000 rows)
- `data_cleaning.ipynb`: cleaning steps with outputs
- `clean_data.py`: the same pipeline as a script

## Steps Performed
1. Inspected the data with `info()`, `isnull()` and `duplicated()`
2. Renamed columns to lowercase snake_case
3. Trimmed whitespace and standardized text (gender, country, names, emails)
4. Fixed data types (age, income, spending score, purchase amount)
5. Converted mixed date formats to `dd-mm-yyyy`
6. Removed 55 duplicate rows
7. Treated invalid ages and capped outliers using the IQR rule
8. Filled missing values: median for numeric columns, mode for gender, `Unknown` for country, `not_provided` for email
9. Validated the result: no duplicates, no nulls (except unknown signup dates), consistent formats

## How to Run
```bash
pip install pandas numpy
python clean_data.py
```
Or open the notebook in Jupyter and choose Run All.

## Result
Cleaned, consistent dataset that is ready for analysis.
