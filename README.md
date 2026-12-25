# Machine Learning-Based Prediction of Age at First Breast Cancer Diagnosis

## 📌 Overview

This project was developed as part of my Summer Internship at Amity University Punjab.

The project focuses on applying machine learning and data analysis techniques to healthcare data for predicting the age at first breast cancer diagnosis.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 🔍 Project Workflow

1. Data Collection
2. Data Cleaning
3. Data Preprocessing
4. Exploratory Data Analysis
5. Feature Selection
6. Train-Test Split
7. Regression Model Development
8. Model Evaluation
9. Model Comparison

## 📊 Evaluation Metrics

- MAE
- MSE
- RMSE
- R²
- MAPE
- Explained Variance


## Dataset
815 NHANES breast cancer observations with a recorded age at first diagnosis.
80:20 train-test split (163 test observations) and 5-fold cross-validation.

## Results
8 regression models were compared. Lasso Regression performed best.

| Metric (test set) | Lasso |
| --- | --- |
| MAE | 7.36 years |
| RMSE | 10.53 years |
| R² | 0.39 |

Mean cross-validation R²: 0.48

## Limitations
Important clinical factors were not included. This is a student comparison of models, not a clinically validated tool.
## 📓 Project Notebook

The complete implementation is available in the Jupyter Notebook included in this repository.

## 🎓 Internship

This project was completed during my Summer Internship at Amity University Punjab, Mohali.

**Internship Duration:** June 1, 2026 – July 15, 2026
