# Maincrafts AI/ML – Task 2

## Feature Engineering, Model Optimization & Performance Comparison

This project implements the Maincrafts Artificial Intelligence & Machine Learning Task 2 using the California Housing Dataset.

### Workflow
- Load the California Housing Dataset
- Separate features and target
- Standardize numerical features
- Split data into training and testing sets
- Train and compare:
  - Linear Regression
  - Ridge Regression
  - Decision Tree Regressor
- Evaluate using RMSE and R²
- Visualize actual vs predicted house prices
- Select the best-performing model

### Results

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 0.7456 | 0.5758 |
| Ridge Regression | 0.7456 | 0.5758 |
| **Decision Tree** | **0.7242** | **0.5997** |

The Decision Tree Regressor is selected because it achieved the lowest RMSE and highest R² score among the tested models.

### Files
- `AI_ML_Task2_Model_Comparison.ipynb` — complete Jupyter Notebook
- `AI_ML_Task2_Report.pdf` — methodology, results, and conclusion

### Requirements

Python 3.x with:
- pandas
- numpy
- scikit-learn
- matplotlib
- jupyter

The California Housing Dataset is loaded through scikit-learn.
