Customer Churn Prediction in Telecom
Project Overview

The Customer Churn Prediction project aims to predict whether a telecom customer is likely to leave (churn) the service using machine learning techniques. This project demonstrates a full workflow from data preprocessing to model evaluation and saving the trained model for deployment.

Dataset

Dataset used: Telco Customer Churn Dataset

Features include demographic information, account details, and service usage.

Target variable: Churn (Yes = 1, No = 0)

Key Columns:

gender, SeniorCitizen, Partner, Dependents

tenure, PhoneService, MultipleLines, InternetService

OnlineSecurity, OnlineBackup, DeviceProtection

TechSupport, StreamingTV, StreamingMovies, Contract

PaymentMethod, MonthlyCharges, TotalCharges, Churn

Project Workflow
1. Data Preprocessing

Removed unnecessary columns (customerID).

Converted TotalCharges to numeric and handled missing values.

Replaced special string values like 'No internet service' and 'No phone service' with 'No'.

2. Feature Encoding

Label Encoding applied for binary categorical columns (Yes/No).

One-Hot Encoding applied for multi-class categorical columns (Contract, InternetService, PaymentMethod).

3. Feature Scaling

Scaled numerical features (tenure, MonthlyCharges, TotalCharges) using StandardScaler for improved model performance.

4. Train-Test Split

Split dataset into training (80%) and testing (20%) sets.

5. Model Training

Logistic Regression

Random Forest Classifier

6. Model Evaluation

Evaluated models using:

Accuracy

Classification Report (Precision, Recall, F1-Score)

Confusion Matrix

Random Forest provided the best performance.

7. Feature Importance

Visualized feature importance using Random Forest’s .feature_importances_.

Most important features included: tenure, Contract, MonthlyCharges, and TotalCharges.

8. Model Saving

Trained Random Forest model saved using joblib for future deployment.

Tools and Libraries

Python 3.x

Pandas, Numpy

Matplotlib, Seaborn

Scikit-learn (LogisticRegression, RandomForestClassifier, LabelEncoder, StandardScaler, train_test_split)

Joblib

Results

Logistic Regression Accuracy: ~XX%

Random Forest Accuracy: ~XX%

Confusion Matrix and classification metrics provide insights into model performance.

Feature importance highlights key drivers of customer churn.

Conclusion

This project demonstrates the end-to-end workflow of a Machine Learning classification problem:

Data cleaning and preprocessing

Feature engineering and encoding

Model training and evaluation

Feature analysis and model saving
