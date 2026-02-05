# Diabetes Prediction using Machine Learning

## Overview
This project predicts whether a patient has diabetes based on medical measurements using supervised machine learning.

## Dataset
The dataset contains clinical features such as glucose level, BMI, age, and insulin.
The target variable indicates diabetes presence (1) or absence (0).

## Methodology
- Data preprocessing and train/test split
- Baseline model: Logistic Regression
- Non-linear model: Random Forest
- Model evaluation using accuracy, confusion matrix, and recall
- Feature importance analysis to interpret model behavior

## Results
Random Forest outperformed Logistic Regression by capturing non-linear relationships.
Feature importance analysis highlighted glucose and BMI as key predictors.

## Tools
Python, pandas, scikit-learn, matplotlib
## How to Run
1. Clone the repository
2. Install required libraries:
   pip install pandas numpy scikit-learn matplotlib
3. Run the Jupyter notebook `diabetes_prediction_ml.ipynb`
