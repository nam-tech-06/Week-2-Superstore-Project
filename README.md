# Week-2-Superstore-Project
WeIntern Data Science Internship – Week 2 Project

# Week 2 – Superstore Sales Data Science Project

**Organization:** WeIntern Pvt. Ltd.  
**Internship Domain:** Data Science  
**Project:** Week 2 Internship Tasks  
**Dataset:** Superstore Sales Dataset

## Project Overview

This project focuses on analyzing Superstore sales data through three major stages: Data Cleaning, Exploratory Data Analysis (EDA), and Sales Prediction using Machine Learning.

The objective is to prepare the dataset, identify meaningful business insights, and develop predictive models to understand sales patterns.

## Tasks Completed

### Task 1 – Data Cleaning and Preprocessing
- Inspected the raw Superstore dataset.
- Checked missing values and duplicate records.
- Standardized column names and reviewed data types.
- Detected and handled selected outliers.
- Applied one-hot encoding to categorical variables.
- Validated and exported the cleaned dataset.

### Task 2 – Exploratory Data Analysis (EDA)
- Performed descriptive statistical analysis.
- Analyzed numerical distributions and correlations.
- Created visualizations using Matplotlib and Seaborn.
- Examined category-wise and region-wise performance.
- Analyzed monthly sales and profit trends.
- Identified key business insights and recommendations.

### Task 3 – Sales Prediction Model
- Prepared data for machine learning.
- Created date-based and historical sales features.
- Applied chronological train-test splitting.
- Trained Linear Regression and Random Forest models.
- Tuned the Random Forest model.
- Evaluated model performance using RMSE, MAE, and R².
- Visualized feature importance and actual vs. predicted sales.

## Dataset Information

- Dataset: Superstore Sales
- Raw Dataset: 10,194 rows and 21 columns
- Cleaned Dataset: 10,194 rows and 42 columns
- Target Variable: `sales`

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- GitHub

## Project Structure

```text
Week-2-Superstore-Project/
│
├── Task-1-Data-Cleaning/
│   ├── Task1_Data_Cleaning.ipynb
│   ├── raw_superstore.csv
│   └── cleaned_superstore.csv
│
├── Task-2-EDA/
│   └── Task2_Exploratory_Data_Analysis.ipynb
│
├── Task-3-Sales-Prediction/
│   └── Task3_Sales_Prediction_Model.ipynb
│
├── PDF-Exports/
│   └── Task2_Exploratory_Data_Analysis.pdf
│
├── Week_2_Final_Analytical_Report.pdf
│
└── README.md
```

## Key Findings

- Office Supplies recorded the highest total sales and profit among product categories.
- The West region recorded the highest total sales and profit among regions.
- The Consumer segment recorded the highest total sales.
- The discount level of 0.45 had the lowest average profit in the analyzed data.

## Model Performance

The tuned Random Forest model achieved the following results:

| Metric | Result |
|---|---:|
| RMSE | 124.228 |
| MAE | 87.6061 |
| R² Score | 0.4303 |

## Project Deliverables

- Task 1 – Data Cleaning Notebook and CSV Datasets
- Task 2 – Exploratory Data Analysis Notebook
- Task 2 – PDF Export
- Task 3 – Sales Prediction Notebook
- Combined Week 2 Final Analytical Report

## Conclusion

This project provided practical experience in data preprocessing, exploratory data analysis, data visualization, feature engineering, and machine learning.

It demonstrates an end-to-end data science workflow, from preparing raw data to extracting business insights and developing predictive models.

**Internship:** WeIntern Pvt. Ltd.  
**Project:** Week 2 – Superstore Sales Analysis
