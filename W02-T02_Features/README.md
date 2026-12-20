# MRS ML Internship – W02-T02: Feature Engineering

## 1. Project Overview

This project focuses on feature engineering and building a baseline classification model using the Titanic dataset.

The objective is to create new meaningful features, train a Logistic Regression model, and evaluate whether feature engineering improves prediction accuracy.

## 2. Dataset

- Dataset: Titanic
- Total Records: 891
- Original Features: 7 input features
- Target Variable: `Survived`
- Target values:
  - 0: Did not survive
  - 1: Survived

## 3. Feature Engineering

Four new features were created:

1. **FamilySize:** Calculates the total family size onboard using `SibSp + Parch + 1`.
2. **IsAlone:** Indicates whether a passenger was traveling alone (1) or with family (0).
3. **AgeGroup:** Groups passengers into four categories: Child, Teen, Adult, and Senior.
4. **FarePerPerson:** Calculates the ticket fare per family member.

The final dataset contains 11 input features and 1 target column.

## 4. Train-Test Split

The dataset was divided into:

- Training set: 80% (712 records)
- Testing set: 20% (179 records)

The split used `random_state=42` and stratification to maintain the target class distribution.

## 5. Feature Scaling

`StandardScaler` was used to standardize numerical features.

- `fit_transform()` was applied to training data.
- `transform()` was applied to testing data.

This approach prevents data leakage from the test set.

## 6. Model Training

A Logistic Regression classifier was trained using:

- Algorithm: Logistic Regression
- Maximum iterations: 1000
- Random state: 42

Two models were evaluated using the same train-test split:

- Baseline Model: Original features only.
- Enhanced Model: Original features plus four engineered features.

## 7. Model Comparison

| Model | Number of Features | Accuracy |
|---|---:|---:|
| Without New Features | 7 | 79.89% |
| With New Features | 11 | 81.01% |

## 8. Conclusion

Feature engineering improved the Logistic Regression model's accuracy from 79.89% to 81.01%, an increase of approximately 1.12 percentage points.

The engineered features provided additional information that slightly improved the model's predictive performance on the Titanic dataset.

## 9. Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

