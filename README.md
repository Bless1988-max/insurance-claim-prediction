# Insurance Claim Prediction

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](https://opensource.org/licenses/MIT)
[![GitHub repo size](https://img.shields.io/github/repo-size/Bless1988-max/insurance-claim-prediction)](https://github.com/Bless1988-max/insurance-claim-prediction)

---

## 💼 Portfolio Summary
**Data Science Capstone Project | Predictive Modeling for Insurance Claims**  

This project demonstrates a full end-to-end machine learning workflow: from data cleaning and preprocessing, to baseline Logistic Regression, and advanced Random Forest modeling. The goal is to predict which policyholders are likely to file an insurance claim, providing actionable insights for risk assessment.  

- **Dataset:** Policyholder demographics, financial info, and engagement metrics  
- **Models:** Logistic Regression (baseline), Random Forest (advanced)  
- **Evaluation:** ROC–AUC (baseline = 0.6851), feature importance, confusion matrix  

> This repository is part of my data science portfolio, showcasing my skills in Python, machine learning, and professional project structure.

---

## 🏷 Project Overview
This project predicts whether a policyholder will file an insurance claim based on historical data. It is built using Python and standard data science libraries, focusing on:

- Data cleaning and preprocessing
- Feature engineering and selection
- Baseline and advanced machine learning models
- Model evaluation using ROC–AUC and other metrics

---

## 📂 Dataset
The dataset includes information about policyholders, such as:

- Demographics (Age, Gender, Geography)
- Policy details (Number of products, Policy tenure)
- Financial metrics (Credit score, Balance)
- Engagement (IsActiveMember)

Files included:

- `Train_data.csv` — Main dataset for training and testing  
- `Variable Description.csv` — Explanation of all features  

> The dataset was split into 80% training and 20% testing, maintaining the original claim distribution.

---

## 🧹 Data Preprocessing
Key preprocessing steps:

1. Handled missing values (imputed where necessary)  
2. Encoded categorical features using one-hot encoding  
3. Standardized numerical features where required  
4. Split data into training and testing sets (stratified)  

> This ensures no data leakage and reliable model evaluation.

---

## 🧠 Modeling

### Baseline Model
**Logistic Regression** was used as the baseline.

- ROC–AUC: `0.6851`  
- Measures the model's ability to distinguish between claim and non-claim cases.

### Advanced Model
**Random Forest Classifier** was implemented to improve predictive performance:

- Captures non-linear relationships  
- Handles feature interactions automatically  
- Provides feature importance for interpretability  

> Model comparison is based on ROC–AUC, precision, recall, and confusion matrix.

---

## 📊 Key Insights
- Certain features (e.g., Age, Number of Products, Balance) have the most impact on claim prediction.  
- Baseline Logistic Regression provides a solid starting point, but Random Forest improves performance and robustness.  
- ROC–AUC scores indicate reliable predictive power suitable for practical insurance use cases.

---

## 🛠 Tools & Libraries
- Python 3.x  
- pandas, numpy, matplotlib, seaborn  
- scikit-learn

---

## 🚀 How to Run
1. Clone the repository:

```bash
git clone https://github.com/Bless1988-max/insurance-claim-prediction.git
`
