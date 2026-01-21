# Insurance Claim Prediction

## 🏷 Project Overview
This project predicts whether a policyholder will file an insurance claim based on historical data. The goal is to provide actionable insights for risk assessment and improve decision-making for insurance providers.

The project is built using Python and standard data science libraries, with a focus on:

- Data cleaning and preprocessing
- Feature engineering and selection
- Baseline and advanced machine learning models
- Model evaluation using ROC–AUC and other metrics

---

##  Dataset
The dataset includes information about policyholders, such as:

- Demographics (Age, Gender, Geography)
- Policy details (Number of products, Policy tenure)
- Financial metrics (Credit score, Balance)
- Engagement (IsActiveMember)

Files included:

- `Train_data.csv` — The main dataset for training and testing  
- `Variable Description.csv` — Explanation of all features  

> **Note:** The dataset was split into 80% training and 20% testing, maintaining the original claim distribution.

---

##  Data Preprocessing

Key preprocessing steps:

1. Handled missing values (imputed where necessary)
2. Encoded categorical features using one-hot encoding
3. Standardized numerical features where required
4. Split data into training and testing sets (stratified)

> This ensures no data leakage and reliable model evaluation.

---

##  Modeling

### Baseline Model

**Logistic Regression** was used as the baseline to evaluate model performance.

- ROC–AUC: `0.6851`  
- This measures the model's ability to distinguish between claim and non-claim cases.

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


