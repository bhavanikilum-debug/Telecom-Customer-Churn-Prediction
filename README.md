# Telecom Customer Churn Prediction

## Project Overview

This project focuses on predicting customer churn for a telecom company using Machine Learning classification techniques.

The objective is to identify customers who are likely to leave the telecom service and understand the factors that contribute to customer churn. This can help telecom companies take proactive retention actions.

## Dataset

The dataset contains 1,000 customer records with information related to:

- Telecom partner
- Gender
- Age
- State
- City
- Pincode
- Date of registration
- Number of dependents
- Estimated salary
- Calls made
- SMS sent
- Data used
- Churn

The original client dataset is not included in this repository.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- Jupyter Notebook

## Project Workflow

### 1. Data Loading

Loaded the telecom customer churn dataset and performed initial data inspection.

### 2. Data Understanding and Basic Checks

Performed basic checks for:

- Dataset shape
- Data types
- Missing values
- Duplicate records
- Statistical summary

The ID column was removed as it was not useful for prediction.

### 3. Exploratory Data Analysis

Analyzed the dataset to understand:

- Churn distribution
- Numerical feature distributions
- Categorical variables
- Relationships between customer characteristics and churn

### 4. Feature Engineering

Created meaningful features from the available customer information, including:

- Total usage
- Salary per dependent
- Usage per day

### 5. Data Preprocessing

The preprocessing steps included:

- Handling categorical variables using encoding
- Feature engineering
- Train-test split
- Feature scaling

### 6. Handling Class Imbalance

The original target distribution was imbalanced:

- Non-Churn: 821
- Churn: 179

SMOTE (Synthetic Minority Oversampling Technique) was applied to the training data to balance the classes.

After SMOTE:

- Non-Churn: 663
- Churn: 663

### 7. Machine Learning Models

The following classification models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Support Vector Machine (SVM)
- Random Forest
- Tuned Random Forest
- XGBoost

### 8. Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 57.5% |
| Decision Tree | 76% |
| SVM | 67% |
| Random Forest | 79% |
| Tuned Random Forest | 79% |
| XGBoost | 79% |

XGBoost and Random Forest achieved the best stable accuracy of approximately 79%.

### 9. Threshold Analysis

Probability threshold tuning was also performed to analyze how changing the classification threshold affects churn detection and business risk identification.

### 10. Important Features

The important features identified during the analysis included:

- Calls made
- Estimated salary
- Total usage
- Salary per dependent
- Usage per day
- Age
- SMS sent
- Data used

### 11. Customer Risk Prediction

A churn risk prediction was generated to identify customers who may require attention.

The final risk prediction showed:

- High Risk: 983 customers
- Low Risk: 17 customers

These predictions can help the telecom company focus retention strategies on customers who are more likely to churn.

## Conclusion

This project demonstrates an end-to-end Machine Learning workflow for telecom customer churn prediction, including data preprocessing, exploratory data analysis, feature engineering, class imbalance handling using SMOTE, model building, evaluation, and threshold analysis.

Among the evaluated models, XGBoost provided strong and stable performance with approximately 79% accuracy.

The project shows how Machine Learning can be used to identify potential churn customers and support proactive customer retention strategies.

## Author

**Bhavani K.**
