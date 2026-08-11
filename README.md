# 🌳 PRODIGY_DS_03 – Decision Tree Classifier

## 📌 Project Overview

This project focuses on building a **Decision Tree Classifier** to predict whether a customer will subscribe to a term deposit based on demographic and behavioral information.

The project uses the **Bank Marketing Dataset** and applies data preprocessing, exploratory analysis, feature encoding, model training, and evaluation to build a machine learning classification model.

This project was completed as part of the **Data Science Internship at Prodigy InfoTech**.

---

## 🎯 Objectives

- Load and understand the Bank Marketing dataset.
- Perform data preprocessing and cleaning.
- Analyze customer demographic and behavioral features.
- Convert categorical variables into numerical representations.
- Split the dataset into training and testing sets.
- Build a Decision Tree Classification model.
- Predict whether customers will subscribe to a term deposit.
- Evaluate the performance of the classification model.
- Analyze important features affecting customer subscription.

---

## 📊 Dataset

The project uses the **Bank Marketing Dataset**, which contains information about customers contacted during marketing campaigns conducted by a Portuguese banking institution.

The goal is to predict whether a customer will subscribe to a **term deposit**.

### Main Features

| Feature | Description |
|---|---|
| `age` | Age of the customer |
| `job` | Type of job |
| `marital` | Marital status |
| `education` | Education level |
| `default` | Whether the customer has credit in default |
| `balance` | Average yearly balance |
| `housing` | Whether the customer has a housing loan |
| `loan` | Whether the customer has a personal loan |
| `contact` | Communication type |
| `day` | Last contact day |
| `month` | Last contact month |
| `duration` | Duration of the last contact |
| `campaign` | Number of contacts during the campaign |
| `pdays` | Number of days since the customer was last contacted |
| `previous` | Number of contacts before the current campaign |
| `poutcome` | Outcome of the previous marketing campaign |
| `y` | Target variable: whether the customer subscribed to a term deposit |

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Loaded the Bank Marketing dataset using Pandas.
- Inspected the dataset structure and data types.
- Checked for missing values.
- Identified categorical and numerical features.
- Encoded categorical variables into numerical values.
- Prepared the target variable for classification.
- Split the dataset into training and testing sets.

---

## 🤖 Machine Learning Model

### Decision Tree Classifier

A **Decision Tree Classifier** was used to predict customer subscription to a term deposit.

The model works by creating a tree-like structure of decision rules based on customer attributes.

The model uses customer information such as:

- Age
- Job
- Marital status
- Education
- Account balance
- Housing loan
- Personal loan
- Contact details
- Campaign information
- Previous campaign outcome

to predict the target variable.

### Target
📈 Model Evaluation

The Decision Tree model is evaluated using classification metrics such as:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix

These metrics help measure how effectively the model predicts whether a customer will subscribe to a term deposit.
The project explores the relationship between customer characteristics and their decision to subscribe to a term deposit.

Important factors that may influence customer subscription include:

Customer age
Job type
Account balance
Housing loan status
Personal loan status
Contact duration
Number of campaign contacts
Previous marketing campaign outcome

The Decision Tree model helps identify which features are most useful for making predictions.

```text
🛠️ Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Visual Studio Code
Git
GitHub

📂 Project Structure
PRODIGY_DS_03/
│
├── decision_tree.py
├── bank-full.csv
└── README.md
