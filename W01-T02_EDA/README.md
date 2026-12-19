# MRS ML Internship – Week 01 Task 02: Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Titanic dataset.

The goal is to understand the dataset, explore passenger characteristics, identify patterns, and analyze factors associated with passenger survival.

## 2. Dataset

- **Dataset:** Titanic Dataset
- **Source:** Kaggle
- **Rows:** 891
- **Columns:** 12
- **Target Variable:** Survived

## 3. Visualizations

The following visualizations were created:

1. Age Distribution – Histogram
2. Fare Distribution – Histogram
3. Survival Count by Sex – Bar Chart
4. Survival Count by Passenger Class – Bar Chart
5. Age Distribution by Survival – Box Plot
6. Correlation Heatmap – Numerical Features

## 4. Key Insights

1. **Age Distribution:** Most passengers were young adults, with the highest concentration between approximately 20 and 35 years old.

2. **Fare Distribution:** Most passengers paid relatively low fares, while a small number paid significantly higher prices.

3. **Survival by Sex:** Female passengers had a survival rate of 74.20%, compared to 18.89% for male passengers.

4. **Survival by Passenger Class:** First-class passengers had the highest survival rate (62.96%), while third-class passengers had the lowest (24.24%).

5. **Age and Survival:** The median age of survivors and non-survivors was approximately 28 years.

## 5. GroupBy Analysis

Survival rates were calculated using `groupby()`:

- **Sex:** Female (74.20%), Male (18.89%).
- **Passenger Class:** First (62.96%), Second (47.28%), Third (24.24%).
- **Embarkation Port:** Cherbourg (55.36%), Queenstown (38.96%), Southampton (33.70%).

## 6. Top 3 Features for Predicting Survival

Based on the EDA results, the three selected features are:

- **Sex:** Showed a strong difference in survival rates.
- **Pclass:** Passenger class was associated with different survival rates.
- **Fare:** Showed a positive correlation with survival (0.26).

These observations are exploratory and do not establish causation.

## 7. Files

- `W01-T02_EDA.ipynb` – Jupyter Notebook containing the analysis and visualizations.
- `age_distribution.png` – Age histogram.
- `fare_distribution.png` – Fare histogram.

## 8. Tools and Libraries

- Python
- Pandas
- Seaborn
- Matplotlib
- Google Colab

## 9. Conclusion

This EDA helped identify patterns in passenger survival and understand relationships between passenger characteristics and survival outcomes.
