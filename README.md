# Retail Sales Forecasting Using Machine Learning

## Project Overview

This project focuses on forecasting retail sales using Machine Learning and analyzing sales patterns using Excel. The project uses historical retail sales data to identify trends and build a model for predicting sales.

## Objectives

- Analyze historical retail sales data.
- Identify sales trends and patterns.
- Perform data preprocessing and feature engineering.
- Build a Machine Learning model for sales forecasting.
- Visualize sales insights using Excel.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Microsoft Excel

## Dataset

The project uses retail store sales data containing information about stores, sales, customers, dates, and other relevant attributes.

The original training dataset is large, so a representative 10,000-row sample is included in this repository due to GitHub file-size limitations.

## Data Preprocessing

The data was cleaned and prepared for Machine Learning. Date-related features were extracted, and relevant variables were used for building the forecasting model.

## Machine Learning

Machine Learning techniques were applied to predict the sales value based on the available features. The model was evaluated using appropriate regression evaluation metrics.

## Model Evaluation

| Model | Test Accuracy | MAE | RMSE |
|---|---:|---:|---:|
| Random Forest | 97.01% | 398.86 | 671.80 |
| XGBoost | 96.03% | 516.50 | 774.43 |
| Decision Tree | 94.32% | 568.92 | 925.94 |
| Linear Regression | 90.07% | 865.01 | 1224.56 |
| KNN | 83.80% | 1034.31 | 1564.48 |

## Best Model

Random Forest performed the best among the models tested, achieving a test accuracy of 97.01% with the lowest MAE and RMSE.

## Data Visualization

Excel was used to create visualizations and analyze sales trends and patterns.

The dashboard provides insights into:

- Sales performance
- Sales trends
- Store performance
- Customer-related patterns
- Other important sales indicators

## Project Files

- `Retail Sales Forecasting using Machine Learning.ipynb` – Jupyter Notebook containing the Python code and Machine Learning analysis
- `train_10000.csv` – Sample of the training dataset
- `store.csv` – Store information dataset
- `Retail_Sales_Dashboard.xlsx` – Excel visualization/dashboard
- `Excel_Project_Report.pdf` – Detailed project report
- 'Excel_Dashboard.png' – Visual representation of the analysis

## Conclusion

This project demonstrates how Machine Learning and data visualization can be used to analyze historical retail data and forecast future sales. The analysis provides useful insights into sales patterns and store performance.
