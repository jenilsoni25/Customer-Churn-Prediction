📊 Customer Churn Prediction – Telecom Industry
📌 Project Overview

Customer churn is one of the most critical challenges in the telecom industry. Acquiring new customers is significantly more expensive than retaining existing ones.
This project aims to predict which customers are likely to churn using machine learning and to identify key drivers behind churn so that businesses can take proactive retention actions.

🎯 Objective

Predict customer churn using historical telecom data

Identify factors that contribute most to churn

Build and evaluate multiple classification models

Translate model outputs into actionable business insights

📂 Dataset

Source: IBM Telco Customer Churn Dataset (Kaggle)

Records: 7,043 customers

Features: 21 (demographics, services, billing, contracts)

Target Variable: Churn (Yes / No)

🧰 Tools & Technologies

Language: Python

Libraries:

pandas, numpy

matplotlib, seaborn

scikit-learn

Models Used:

Logistic Regression

Random Forest Classifier

🔍 Project Workflow
1️⃣ Data Understanding

Checked dataset shape, data types, missing values, duplicates

Identified target variable and class imbalance

Detected incorrect data type in TotalCharges

2️⃣ Exploratory Data Analysis (EDA)

Key insights discovered:

Customers with short tenure churn more

Month-to-month contracts have the highest churn

High monthly charges increase churn risk

Electronic check payment method shows higher churn

Fiber optic internet users churn more than DSL users

3️⃣ Data Preprocessing & Feature Engineering

Dropped irrelevant identifier (customerID)

Fixed TotalCharges data type and handled missing values

Encoded categorical variables using One-Hot Encoding

Scaled numerical features

Performed stratified train-test split to handle imbalance

4️⃣ Model Building
Model	Purpose
Logistic Regression	Baseline & interpretability
Random Forest	Capture non-linear patterns

Metrics used:

Accuracy

Recall (priority metric)

ROC-AUC

5️⃣ Model Evaluation

Confusion Matrix

Classification Report

ROC Curve comparison

Feature Importance analysis

Final Model Selected: ✅ Random Forest

Reason: Higher recall and ROC-AUC → fewer missed churners

📈 Key Results

Random Forest outperformed Logistic Regression

Better identification of churn-prone customers

Strong discrimination capability (ROC-AUC)

💡 Business Insights & Recommendations

Promote long-term contracts to reduce churn

Focus retention efforts on early-tenure customers

Offer incentives to customers with high monthly charges

Encourage auto-payment methods

Use churn predictions to trigger proactive retention campaigns

✅ Conclusion

This project demonstrates an end-to-end machine learning pipeline, from raw data exploration to business-driven insights.
The solution can help telecom companies reduce customer churn, improve retention strategies, and minimize revenue loss.

📌 Author

Jenil
MSc Data Science
Aspiring Data Analyst / Data Scientist

