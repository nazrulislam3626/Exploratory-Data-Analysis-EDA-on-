# Python, NumPy and pandas Fundamentals

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

A short foundations notebook covering the Python building blocks used in my later data and credit-risk projects.

## What it covers

| Topic | Examples in the notebook |
|---|---|
| Python basics | Variables, control flow, a small Python program |
| Data structures | Lists, list operations |
| Functions and modules | A `multiply` function; `math` / `random` to generate numbers |
| pandas | Generating a sales CSV, loading it into a DataFrame, inspecting the first rows |
| NumPy | Mean, sum and standard deviation on arrays |

## Why NumPy and pandas matter

- **NumPy** gives fast, memory-efficient arrays and vectorised maths (linear algebra, random numbers). Most of the scientific Python stack, pandas included, is built on it.
- **pandas** adds the DataFrame: a labelled, spreadsheet-like table that makes loading, cleaning, joining, reshaping and summarising data straightforward, with built-in handling of missing values.

Together they are the base of almost every data-analysis workflow in Python.

## How to run

Open [`Assignment_1.ipynb`](Assignment_1.ipynb) and click *Open in Colab*, or locally:

```bash
pip install -r requirements.txt
jupyter notebook Assignment_1.ipynb
```

## Next steps

These fundamentals are applied in:
- [Exploratory Data Analysis and Visualization](https://github.com/nazrulislam3626/Exploratory-Data-Analysis-EDA-and-Data-Visualization-)
- [Credit Risk Prediction using ML](https://github.com/nazrulislam3626/Credit-Risk-Prediction-using-Machine-Learning-Models)
- [IFRS 9 ECL Modeling](https://github.com/nazrulislam3626/IFRS-9-Expected-Credit-Loss-ECL-Modeling-using-Advanced-Machine-Learning)
