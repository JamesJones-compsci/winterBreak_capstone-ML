Winter Break Capstone Project: Predicting Customer Churn
Project Overview

The goal of this project is to predict whether a customer will churn (leave) or stay with a company based on demographic, service usage, and account information. Churn prediction is a common business problem, allowing companies to identify at-risk customers and implement retention strategies.

This project uses a real-world, messy dataset — the Telco Customer Churn Dataset — which contains mixed data types, missing values, categorical variables, and an imbalanced target (Yes/No for churn). The project workflow follows a typical end-to-end data science pipeline, including data cleaning, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and evaluation.

Data Understanding and Cleaning

The dataset contains numerical and categorical features, including customer demographics, account details, and service usage. Initial inspection identified:

Columns with missing values (e.g., TotalCharges)

Categorical columns requiring encoding (e.g., Contract, Gender)

An imbalanced target variable (Churn), with a higher proportion of “No” responses

Cleaning steps included:

Dropping irrelevant columns (e.g., customerID)

Stripping column names and converting data types as needed

Handling missing values using mean/median imputation

Documenting every decision to maintain reproducibility

EDA involved visualizing distributions of numerical variables using histograms and boxplots, and examining churn rates by categorical features. Key observations included:

Customers with month-to-month contracts were more likely to churn

Longer-term contracts (one-year or two-year) had lower churn rates

Certain payment methods and internet services were associated with higher churn

Feature Engineering

Feature engineering focused on converting categorical variables to numerical formats compatible with machine learning models:

Ordinal Encoding: Used for features with natural order, e.g., Contract (“Month-to-month” < “One year” < “Two year”)

One-Hot Encoding: Applied to nominal categorical features without intrinsic order, e.g., Gender, PaymentMethod

After encoding, the dataset was split into training (80%) and test (20%) sets to evaluate model performance on unseen data. A random seed (random_state=42) was set for reproducibility.

Model Training and Tuning

Two models were trained as baseline and tuned for performance:

Logistic Regression

Linear, interpretable model

Cross-validated using cross_val_score (5-fold)

Hyperparameters tuned via GridSearchCV (C and solver)

Decision Tree Classifier

Nonlinear model capable of capturing complex relationships

Cross-validated similarly

Hyperparameters tuned via GridSearchCV (max_depth and min_samples_split)

F1-score was used as the primary evaluation metric because the target is imbalanced. Accuracy alone can be misleading in such scenarios.

Model Evaluation

Final evaluation on the test set included:

Confusion Matrices: Provided a visual breakdown of true positives, true negatives, false positives, and false negatives.

Classification Reports: Showed precision, recall, and F1-score per class.

ROC Curves and AUC: Evaluated the models’ ability to distinguish churners from non-churners.

Observations:

Logistic Regression achieved a higher mean F1-score (~0.58), indicating a better balance between precision and recall

Decision Tree had a lower mean F1 (~0.49), suggesting possible overfitting

ROC-AUC confirmed Logistic Regression was more reliable overall

Business Interpretation:

False negatives (failing to identify churners) are more costly than false positives.

The model can guide targeted retention campaigns for at-risk customers.

Logistic Regression was chosen for its interpretability and consistent performance.

Conclusion and Deliverables

This project demonstrates a full end-to-end workflow for a real-world classification problem:

Data Cleaning and EDA: Understanding the dataset and preparing features

Feature Engineering: Encoding categorical variables appropriately

Model Training and Tuning: Logistic Regression and Decision Tree with cross-validation and hyperparameter optimization

Evaluation and Interpretation: Metrics, confusion matrices, ROC-AUC, and business implications

Final Deliverables:

One clean Jupyter Notebook with code and visualizations

Written summary (this document)

GitHub repository ready for sharing and internship/portfolio use

This project not only reinforces technical skills in Python and machine learning but also strengthens the ability to interpret results in a business context — a critical skill for applied data science.