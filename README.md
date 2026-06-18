# Diabetes Prediction using UCI Pima Indians Dataset

## Overview
Developed an end-to-end machine learning pipeline to predict diabetes using the UCI Pima Indians Diabetes Dataset. The project includes data preprocessing, exploratory data analysis, feature engineering, class imbalance handling, model comparison, hyperparameter tuning, and performance evaluation.

## Dataset
- Source: UCI Pima Indians Diabetes Dataset
- Records: 768 patients
- Target: Diabetes Outcome (0 = No Diabetes, 1 = Diabetes)

## Skills Demonstrated
- Python
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Missing Value Imputation (KNN Imputer)
- Data Visualization
- Feature Scaling (RobustScaler)
- Imbalanced Data Handling (SMOTE)
- Machine Learning Classification
- Hyperparameter Tuning (GridSearchCV)
- Model Evaluation & Threshold Optimization
- Feature Importance Analysis
- Git & GitHub

## Technologies Used
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- YData Profiling
- Jupyter Notebook

## Project Workflow
1. Data collection and inspection.
2. Train/Validation/Test split.
3. Missing value treatment using KNN Imputer.
4. Exploratory Data Analysis (EDA).
5. Feature engineering:
   - BMI Category
   - Age Group
   - Glucose × BMI
   - Glucose × Age
   - Insulin/Glucose Ratio
   - High-Risk Indicator
6. Feature scaling using RobustScaler.
7. Class balancing using SMOTE.
8. Model comparison:
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Gradient Boosting
   - SVM
   - KNN
   - XGBoost
9. Hyperparameter tuning using GridSearchCV.
10. Threshold optimization for recall improvement.
11. Final evaluation on unseen test data.
12. Feature importance and ROC analysis.

## Key Highlights
- Applied KNN Imputation to handle medically invalid zero values.
- Engineered domain-specific healthcare features.
- Addressed class imbalance using SMOTE.
- Tuned KNN using GridSearchCV with Recall as the optimization metric.
- Optimized classification threshold to improve diabetes detection.
- Evaluated performance using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

## Author
**Quinton Pang Yi Xuan**
