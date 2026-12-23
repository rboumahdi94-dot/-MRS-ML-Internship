# W03-T01: Linear Regression – Predicting Numbers

## Objective
Build a Linear Regression model to predict California house prices and evaluate its performance using MAE, RMSE, and R².

## Dataset
- **Dataset:** California Housing
- **Samples:** 20,640
- **Features:** 8
- **Target:** Median house value (`Price`)
- **Target unit:** $100,000

## Model
- Algorithm: Linear Regression
- Train/Test Split: 80% / 20%
- Random State: 42

## Evaluation Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 0.5332 | 0.7456 | 0.5758 |
| Baseline | 0.9061 | 1.1449 | -0.0002 |

## Key Findings
- Linear Regression performed better than the baseline.
- The model achieved an R² score of approximately 57.58%.
- Median income (`MedInc`) has a positive coefficient.
- Some predictions have large errors, as shown in the Predicted vs Actual plot.
- The target values are capped at approximately 5.0.

## Files
- `W03-T01_LinearRegression.ipynb`: Complete notebook with code, outputs, visualizations, and explanations.

## Conclusion
The Linear Regression model learned useful relationships between the dataset features and house prices. However, some prediction errors remain, indicating that the model does not explain all variations in house values.
