# Customer-Churn-Analysis-and-Prediction
Data Science Internship Project - Customer Churn Analysis and Prediction using Machine Learning


# Customer Churn Analysis & Prediction

### Turning Customer Data into Actionable Business Insights with Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

<p align="center">
  <strong>Data Science Internship Project | SaiKet Systems</strong>
</p>

---

## Overview

Customer churn is a major challenge for businesses because losing existing customers can affect revenue, customer relationships, and long-term growth.

**Customer Churn Analysis & Prediction** is an end-to-end Data Science and Machine Learning project developed to understand customer churn patterns, identify important customer characteristics, and predict potential customer churn.

Using the Telco Customer Churn dataset, this project combines data preprocessing, exploratory data analysis, customer segmentation, machine learning, and business recommendations into a structured analytical workflow.

**The goal is simple: transform raw customer data into meaningful insights that can support smarter customer-retention decisions.**

## Table of Contents

- [Project Objectives](#project-objectives)
- [Technology Stack](#technology-stack)
- [Project Workflow](#project-workflow)
- [Machine Learning Approach](#machine-learning-approach)
- [Model Evaluation](#model-evaluation)
- [Business Insights](#business-insights)
- [Project Structure](#project-structure)
- [Installation and Execution](#installation-and-execution)
- [Key Deliverables](#key-deliverables)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)

## Project Objectives

- Analyze customer churn behavior and trends.
- Clean and prepare customer data for analysis.
- Perform Exploratory Data Analysis (EDA).
- Identify factors associated with customer churn.
- Segment customers based on tenure, monthly charges, and contract type.
- Build machine learning models to predict customer churn.
- Evaluate and compare predictive model performance.
- Develop actionable business recommendations for customer retention.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| Jupyter Notebook | Development and experimentation |
| Joblib | Model persistence |
| Git & GitHub | Version control and project hosting |

## Project Workflow

The project is organized into six major tasks.

### 01. Data Preparation

- Imported and explored the Telco Customer Churn dataset.
- Inspected data types and missing values.
- Converted `TotalCharges` into numeric format.
- Handled missing values.
- Applied categorical feature encoding.
- Prepared training and testing datasets.

### 02. Exploratory Data Analysis

- Analyzed customer churn distribution.
- Investigated gender-wise churn patterns.
- Examined partner and dependent characteristics.
- Analyzed customer tenure.
- Compared churn across contract types.
- Investigated payment method patterns.
- Created visualizations to understand customer behavior.

### 03. Customer Segmentation

- Created customer groups based on tenure.
- Segmented customers using monthly charges.
- Analyzed contract-based customer groups.
- Calculated customer churn counts and rates.
- Identified potential high-value customer segments for further analysis.

### 04. Churn Prediction

Implemented and compared machine learning algorithms:

- Logistic Regression
- Decision Tree Classifier

Additional implementation:
- Model comparison.
- Hyperparameter optimization using GridSearchCV.
- Churn prediction generation.
- Trained model export using Joblib.

### 05. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC Curve
- ROC-AUC Score

Also performed feature importance analysis to understand the contribution of input variables to the selected model.

### 06. Business Recommendations

Developed data-driven recommendations focusing on:

- Improving new customer onboarding.
- Encouraging long-term customer engagement.
- Reviewing payment experience.
- Understanding customer pricing concerns.
- Improving personalized customer communication.
- Supporting customer retention strategies.

## Machine Learning Approach

Two classification algorithms were explored:

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Baseline classification model |
| Decision Tree Classifier | Tree-based classification model |

**Hyperparameter Tuning:** GridSearchCV was applied to optimize Decision Tree parameters, using recall as the model-selection metric.

**Selected Model:** Tuned Decision Tree Classifier.

The final model was saved for reuse and prediction.

## Model Evaluation

The model was evaluated using multiple classification metrics rather than relying only on accuracy.

| Metric | What it measures |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Reliability of predicted churn cases |
| Recall | Identification of actual churn cases |
| F1-Score | Balance between precision and recall |
| ROC-AUC | Separation between churn and non-churn classes |

*Actual evaluation scores and visualizations can be added here after final verification.*

## Business Insights & Value

The analysis provides a structured way to understand customer behavior and identify groups that may require additional attention.

Potential business applications include:

- Identifying customer segments with higher churn rates.
- Understanding the relationship between contract type and churn.
- Studying tenure and payment-related churn patterns.
- Supporting targeted customer-retention campaigns.
- Helping businesses make data-informed decisions.

## Project Structure

```text
Customer-Churn-Analysis-and-Prediction/
│
├── Task 1 - Data Preparation/
│   ├── Cleaned_Customer_Churn.csv
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── Task 2 - EDA/
│   ├── EDA_Analysis_Dataset.csv
│   ├── Contract_Churn_Analysis.csv
│   ├── Gender_Churn_Analysis.csv
│   └── Payment_Churn_Analysis.csv
│
├── Task 3 - Customer Segmentation/
│
├── Task 4 - Churn Prediction/
│   ├── Best_Churn_Model.pkl
│   ├── Churn_Predictions.csv
│   ├── Feature_Importance.csv
│   └── Model_Comparison.csv
│
├── Task 5 - Model Evaluation/
│   ├── Feature_Importance.csv
│   └── Final_Evaluation_Report.csv
│
├── Task 6 - Business Recommendations/
│   └── Business_Recommendations.csv
│
├── Final Project Report/
│   └── Project_Summary.txt
│
└── README.md
```

## Installation & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Customer-Churn-Analysis-and-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Customer-Churn-Analysis-and-Prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells in sequence.

*Note: Place the Telco Customer Churn dataset in the appropriate working directory before running the analysis.*

## Key Deliverables

- Cleaned and preprocessed dataset.
- Exploratory data analysis outputs.
- Customer segmentation reports.
- Machine learning classification models.
- Customer churn prediction results.
- Model evaluation reports.
- Feature importance analysis.
- Business recommendations.
- Final project summary.

## Learning Outcomes

This project strengthened my practical understanding of:

- Python-based data analysis.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Data visualization.
- Customer segmentation techniques.
- Machine learning classification.
- Hyperparameter tuning.
- Model evaluation and interpretation.
- Translating analytical results into business recommendations.

## About the Project

| Details | Information |
|---|---|
| Project | Customer Churn Analysis & Prediction |
| Domain | Data Science & Machine Learning |
| Organization | SaiKet Systems |
| Project Type | Internship Project |
| Developer | Mathusri A. |
| Education | B.Tech – Information Technology |
| Graduation Batch | 2027 |

## Author

**Mathusri A.**

B.Tech Information Technology | 2027

Aspiring Data Science and AI/ML Professional

<p align="center">
  <strong>Transforming Data into Insights. Building Intelligence through Machine Learning.</strong>
</p>

<p align="center">
  Thank you for exploring my project!
</p>
