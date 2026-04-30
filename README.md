# Telco Customer Churn Analysis & Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> A complete end-to-end machine learning project to identify customers likely to churn in a telecommunications company, using Logistic Regression, Decision Tree, and Random Forest classifiers.

---

## Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Models & Results](#-models--results)
- [Key Insights](#-key-insights)
- [Getting Started](#-getting-started)
- [Requirements](#-requirements)
- [License](#-license)

---

## Overview

Customer churn — when a customer stops using a service — is one of the most costly problems in the telecom industry. This project builds a **binary classification model** to predict whether a customer will churn based on their account details, usage patterns, and service subscriptions.

**Goals:**
- Perform thorough exploratory data analysis (EDA)
- Engineer and select the most predictive features
- Train and compare multiple ML classifiers
- Identify the best-performing model for production use

---

## Dataset

| Property       | Detail                          |
|----------------|---------------------------------|
| Source         | Telco Customer Churn Dataset    |
| Rows           | 7,043 customers                 |
| Features       | 20 input features + 1 target    |
| Target         | `Churn` (Yes / No)              |
| Class Balance  | ~73.5% No Churn / ~26.5% Churn  |

**Feature Categories:**
- **Demographics:** gender, SeniorCitizen, Partner, Dependents
- **Account Info:** tenure, Contract, PaperlessBilling, PaymentMethod
- **Services:** PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies
- **Charges:** MonthlyCharges, TotalCharges

---

## Project Structure

```
telco-churn-prediction/
│
├──  Churn_Analysis_and_Prediction_Project.ipynb   # Main Jupyter Notebook
├──  data/
│   └── Telco_Customer_Churn_Dataset.csv             # Raw dataset
├──  README.md                                     # Project documentation
├──  requirements.txt                              # Python dependencies
└──  .gitignore                                    # Git ignore rules
```

---

##  Methodology

The project follows a structured ML pipeline:

```
Raw Data
   │
   ▼
Data Cleaning & Type Conversion
   │
   ▼
Exploratory Data Analysis (EDA)
   │
   ▼
Encoding Categorical Variables
   │
   ▼
Feature Importance (Random Forest)
   │
   ▼
Train-Test Split (80/20, stratified)
   │
   ▼
Feature Scaling (StandardScaler)
   │
   ▼
Model Training & Evaluation
   │
   ▼
Best Model Selection → Random Forest
```

**Steps in detail:**

1. **Data Cleaning** — Converted `TotalCharges` to numeric, imputed missing values with median, dropped `customerID`
2. **EDA** — Visualized churn distribution, contract types, and monthly charges
3. **Encoding** — Applied one-hot encoding to all categorical variables
4. **Feature Selection** — Ranked top 15 features using Random Forest feature importances
5. **Modeling** — Trained Logistic Regression, Decision Tree, and Random Forest
6. **Evaluation** — Compared models using Accuracy, Precision, Recall, F1-Score, and ROC-AUC

---

##  Models & Results

| Model               | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---------------------|----------|-----------|--------|----------|---------|
| Logistic Regression | ~80%     | ~65%      | ~55%   | ~60%     | ~84%    |
| Decision Tree       | ~72%     | ~50%      | ~52%   | ~51%     | ~65%    |
| **Random Forest**   | **~80%** | **~67%**  | **~49%** | **~57%** | **~83%** |

>  **Random Forest** was selected as the final model based on its overall performance and robustness to overfitting.

---

##  Key Insights

- Customers on **Month-to-Month contracts** have a significantly higher churn rate than those on one- or two-year contracts.
- Higher **Monthly Charges** correlate with increased churn probability.
- **Tenure** is one of the most important features — newer customers are more likely to churn.
- Customers without **Online Security** or **Tech Support** services tend to churn more.
- **Electronic check** payment method is associated with higher churn compared to other methods.

---

##  Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/telco-churn-prediction.git
cd telco-churn-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch the notebook

```bash
jupyter notebook Churn_Analysis_and_Prediction_Project.ipynb
```

> Make sure the dataset CSV is placed inside the `data/` folder, or update the file path in the notebook accordingly.

---

##  Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

See [`requirements.txt`](requirements.txt) for pinned versions.

---

##  Author

Made with  as a machine learning portfolio project.  
Feel free to fork, star , and contribute!
# Churn-Analysis-and-Prediction-Project
The primary responsibility in this project is to perform a comprehensive Customer Churn Analysis using machine learning to identify at-risk subscribers for a telecommunications company. You are tasked with managing the end-to-end data pipeline, which includes loading the Telco dataset, performing data cleaning
