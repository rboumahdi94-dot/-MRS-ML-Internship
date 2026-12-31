# House Price Predictor

## 1. Problem Statement

The goal of this project is to build a machine learning model that predicts house prices based on housing and neighborhood features.

Potential users include real estate analysts, property researchers, and housing market professionals.

## 2. Dataset

- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn
- **Number of records:** 20,640
- **Original columns:** 9
- **Final columns after feature engineering:** 11
- **Target:** `MedHouseVal`

The target represents median house values in units of $100,000.

## 3. Method

The project followed these steps:

1. Loaded and explored the dataset.
2. Checked missing values and data distributions.
3. Created two new features:
   - `RoomsPerPerson`
   - `BedroomsRatio`
4. Split the data into 80% training and 20% testing sets.
5. Trained and compared three regression models:
   - Linear Regression
   - Ridge Regression
   - Lasso Regression
6. Used GridSearchCV with 5-fold cross-validation to select Ridge and Lasso alpha values.
7. Evaluated the models using MAE, RMSE, and R².

## 4. Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.4862 | 0.6753 | 0.6519 |
| Ridge Regression | 0.4862 | 0.6754 | 0.6519 |
| Lasso Regression | 0.4908 | 0.6823 | 0.6447 |

**Best Model:** Linear Regression.

It achieved the lowest MAE and RMSE, with an R² of 0.6519.

Selected hyperparameters:
- Ridge alpha: 1.0
- Lasso alpha: 0.01

Lasso retained all 10 features with non-zero coefficients at the selected alpha.

## 5. Limitations

- The dataset represents California housing data, not the entire housing market.
- The observations describe geographic areas rather than individual properties.
- The target values have an upper limit around 5.0 (approximately $500,000).
- Linear models may not capture complex non-linear relationships.
- The dataset may not reflect current housing prices.

## 6. How to Run

1. Install Python and the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

2. Open the notebook:

`W03-T02_HousePrice.ipynb`

3. Run all cells in order.

The California Housing dataset is loaded directly using Scikit-learn.
