# Student Performance Analysis

A beginner-friendly exploratory data analysis project for the Data Science internship task. It uses Python, pandas, Matplotlib, Seaborn, and Jupyter Notebook to load, clean, analyze, and visualize the UCI Student Performance Mathematics dataset.

## Project structure
```
Student_Performance_Analysis/
├── data/                         # Put student-mat.csv here
├── notebooks/
│   └── Student_Performance_Analysis.ipynb
├── outputs/plots/                # Charts saved by the notebook
├── requirements.txt
└── README.md
```

## Setup and run
1. Install Python 3.9 or newer.
2. Open a terminal in this project folder.
3. Install dependencies: `pip install -r requirements.txt`
4. Start Jupyter: `jupyter notebook`
5. Open `notebooks/Student_Performance_Analysis.ipynb` and choose **Run All**.

The notebook attempts to download `student-mat.csv` automatically. If that fails, download the Mathematics CSV from the [UCI Student Performance dataset](https://archive.ics.uci.edu/dataset/320/student+performance) and save it as `data/student-mat.csv`. The loader handles both semicolon-separated and comma-separated CSV files.

## Analysis included
- Dataset shape, data types, summary statistics, and missing-value checks
- Duplicate removal and handling of missing values in analysis fields
- Average final grade (`G3`) and count of students scoring above 15
- Pearson correlation between study-time category and final grade
- Average final grade by gender
- Histogram, study-time scatter/strip plot, and gender comparison bar chart

## Notes
`studytime` is an ordinal category (1 to 4), so its Pearson correlation with `G3` is a simple linear association measure. Correlation does not imply causation. Gender comparisons are descriptive and should not be generalized beyond this sample.

## Dataset citation
Cortez, P. & Silva, A. (2008). *Using data mining to predict secondary school student performance*. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/320/student+performance
