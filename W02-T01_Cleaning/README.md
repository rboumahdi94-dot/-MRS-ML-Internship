# MRS ML Internship – Week 2
## Task 03: Data Cleaning – Missing Values, Duplicates and Outliers

## 1. Project Overview

This project focuses on cleaning the Titanic dataset to prepare it for machine learning.

The main objectives were to handle missing values, detect and remove duplicate rows, identify outliers, encode categorical features, and save the final cleaned dataset.

## 2. Dataset Information

- **Dataset:** Titanic Dataset
- **Source:** Kaggle – YasserH Titanic Dataset
- **Original Rows:** 891
- **Original Columns:** 12
- **Target Variable:** `Survived`

## 3. Missing Values Analysis

The original dataset contained missing values in three columns:

| Column | Missing Values | Percentage |
|---|---:|---:|
| Age | 177 | 19.87% |
| Cabin | 687 | 77.10% |
| Embarked | 2 | 0.22% |

### Cleaning Decisions

- **Age:** Missing values were replaced with the median (28.0) because the median is less sensitive to extreme values.
- **Cabin:** The column was removed because approximately 77.10% of its values were missing.
- **Embarked:** Missing values were replaced with the mode because only two values were missing.

After this step, all remaining columns had zero missing values.

## 4. Duplicate Removal

Duplicate rows were checked using Pandas `duplicated()` method.

- Duplicate rows found: 0
- Duplicate rows removed: 0
- Remaining rows: 891

No duplicate rows were found in the dataset.

## 5. Outlier Detection and Treatment

Outliers in `Age` and `Fare` were detected using box plots and the Interquartile Range (IQR) rule.

### Age

| Metric | Value |
|---|---:|
| Q1 | 22.0 |
| Q3 | 35.0 |
| IQR | 13.0 |
| Lower Bound | 2.5 |
| Upper Bound | 54.5 |
| Detected Outliers | 66 |

### Fare

| Metric | Value |
|---|---:|
| Q1 | 7.9104 |
| Q3 | 31.0 |
| IQR | 23.0896 |
| Lower Bound | -26.724 |
| Upper Bound | 65.6344 |
| Detected Outliers | 116 |

### Decision: Keep Outliers

The detected outliers were kept because they may represent valid observations, such as young children, elderly passengers, and passengers who paid higher ticket fares.

Removing these values could result in losing useful information.

## 6. Encoding Categorical Features

Categorical columns were converted into numerical values.

### Sex Encoding

| Original Value | Encoded Value |
|---|---:|
| male | 0 |
| female | 1 |

### Embarked Encoding

| Original Value | Encoded Value |
|---|---:|
| C | 0 |
| Q | 1 |
| S | 2 |

## 7. Dropping Unused Columns

The following columns were removed:

| Column | Reason |
|---|---|
| PassengerId | Identifier, not directly useful as a predictive feature. |
| Name | Text information not used in this task. |
| Ticket | High-cardinality identifier not directly used. |
| Cabin | Removed because of its high percentage of missing values. |

The `SibSp` and `Parch` columns were kept because they provide useful family-related information.

The `Survived` column was retained as the target variable.

## 8. Before and After Comparison

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Rows | 891 | 891 |
| Columns | 12 | 8 |
| Missing Values | 866 | 0 |
| Duplicate Rows | 0 | 0 |
| Categorical Columns | 5 | 0 |
| Numerical Columns | 7 | 8 |

### Final Dataset Columns

- Survived
- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

## 9. Final Output

The cleaned dataset was saved as:

`titanic_clean.csv`

Final dataset dimensions: **891 rows × 8 columns**.

All remaining columns contain zero missing values.

## 10. Tools and Libraries

- Python
- Pandas
- Seaborn
- Matplotlib
- Google Colab

## 11. Conclusion

This task provided practical experience in data cleaning using Python and Pandas.

I learned how to identify and handle missing values, detect duplicates, analyze outliers using the IQR method, encode categorical features, and prepare a clean dataset for future machine learning tasks.
