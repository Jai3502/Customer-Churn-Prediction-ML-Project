# Customer-Churn-Prediction-ML-Project
End-to-End Customer Churn Prediction project using Machine Learning with EDA, Feature Engineering, SMOTE, Hyperparameter Tuning, SHAP Explainability, and Multiple Classification Models.
# Customer Churn Prediction using Machine Learning

An End-to-End Machine Learning project that predicts whether a customer is likely to churn (leave a service) based on customer demographics, account information, and service usage patterns.

This project demonstrates the complete Data Science workflow including data preprocessing, exploratory data analysis (EDA), feature engineering, model building, hyperparameter tuning, class imbalance handling, and model explainability.

---

##  Project Objective

Customer churn is one of the biggest challenges faced by subscription-based businesses. The objective of this project is to build a predictive model that can identify customers who are likely to leave the company, enabling proactive customer retention strategies.

---

##  Dataset Information

The dataset contains customer-related information such as:

- Customer Demographics
- Internet Services
- Contract Details
- Payment Methods
- Monthly Charges
- Total Charges
- Customer Tenure
- Churn Status (Target Variable)

### Target Variable

| Value | Meaning |
|---------|----------|
| Yes | Customer Churned |
| No | Customer Retained |

---

##  Tech Stack

### Programming Language
- Python

### Libraries Used
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- LightGBM
- CatBoost
- SHAP
- Imbalanced-Learn (SMOTE)
- Joblib

---

##  Project Workflow

### 1. Data Understanding
- Dataset inspection
- Data types analysis
- Statistical summary
- Missing value detection

### 2. Data Cleaning
- Converted incorrect data formats
- Handled missing values
- Removed inconsistencies

### 3. Exploratory Data Analysis (EDA)
Performed detailed analysis on:

- Churn Distribution
- Gender vs Churn
- Contract Type vs Churn
- Monthly Charges Analysis
- Correlation Heatmap
- Customer Segmentation

### 4. Data Preprocessing
- Label Encoding
- Feature Scaling
- Train-Test Split

### 5. Model Building

The following machine learning models were trained and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier
- LightGBM Classifier
- CatBoost Classifier

### 6. Handling Class Imbalance

Implemented:

- SMOTE (Synthetic Minority Oversampling Technique)

to improve prediction performance for minority classes.

### 7. Hyperparameter Tuning

Used GridSearchCV to optimize model performance.

### 8. Model Explainability

Implemented SHAP (SHapley Additive Explanations) for:

- Feature Importance Analysis
- Model Interpretation
- Understanding Churn Drivers

---

##  Evaluation Metrics

Models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

---

##  Key Features

✅ End-to-End Machine Learning Pipeline

✅ Multiple Classification Models

✅ Class Imbalance Handling with SMOTE

✅ Hyperparameter Optimization

✅ Model Explainability using SHAP

✅ Feature Engineering

✅ Business Insights Generation

---

##  Project Structure

```bash
Customer-Churn-Prediction-ML-Project/
│
├── Customer_Churn_Prediction.ipynb
├── customer_churn_model.pkl
├── README.md
├── requirements.txt
│
├── dataset/
│   └── churn_data.csv
│
└── images/
    ├── churn_distribution.png
    ├── correlation_heatmap.png
    └── shap_summary.png
```

---

##  Model Saving

```python
import joblib

joblib.dump(model, "customer_churn_model.pkl")
```

Load Model:

```python
model = joblib.load("customer_churn_model.pkl")
```

---

##  Business Impact

This solution can help organizations:

- Improve Customer Retention
- Reduce Revenue Loss
- Identify High-Risk Customers
- Optimize Marketing Campaigns
- Increase Customer Lifetime Value (CLV)

---

##  Future Improvements

- Deploy using Streamlit
- Create Interactive Dashboard
- Real-Time Prediction API
- Advanced Ensemble Models
- Cloud Deployment (AWS/Azure)

---

##  Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

It motivates me to build more Data Science and Machine Learning projects.
