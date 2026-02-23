# ❤️ Heart Failure Risk Prediction (Medical-Aware ML)

## 📌 Project Overview
This project focuses on predicting **mortality risk in heart failure patients**
using clinical records and machine learning.

The primary objective is to build a **medical-aware, recall-oriented classification model**
that minimizes **False Negatives**, as missing a high-risk patient can have severe
clinical consequences.

---

## 📊 Dataset
- **Source:** Heart Failure Clinical Records Dataset
- **Number of samples:** 299
- **Target variable:** `DEATH_EVENT`
  - 0 = Alive
  - 1 = Death
- **Features:** Demographic, clinical, and laboratory measurements

Key features include:
- Age
- Ejection Fraction
- Serum Creatinine
- Serum Sodium
- Blood Pressure, Diabetes, Smoking, etc.

---

## 🧪 Exploratory Data Analysis (EDA)
EDA was performed to assess:
- Class imbalance
- Feature distributions
- Feature–target relationships
- Medical relevance of predictors

Key medical insights:
- Low **ejection fraction** strongly correlates with mortality
- High **serum creatinine** reflects renal dysfunction and poor prognosis
- **Age** and **hyponatremia** increase mortality risk

Notebook:
- `notebooks/01_eda.ipynb`

---

## 🤖 Baseline Model: Logistic Regression
A Logistic Regression model was used as an interpretable baseline.

Design choices:
- Feature scaling via `StandardScaler`
- Class imbalance handled using `class_weight="balanced"`

Baseline performance:
- Threshold = 0.50
- Recall ≈ **0.526**
- False Negatives = **9**

Notebook:
- `notebooks/02_logistic_baseline.ipynb`

---

## 🎯 Evaluation Strategy (Medical-Aware)
Given the clinical context:
- **Recall for DEATH_EVENT = 1** is prioritized over accuracy
- False Negatives are considered more dangerous than False Positives
- Decision thresholds are explicitly tuned as a **medical risk decision**

---

## 🔧 Threshold Optimization
Instead of using the default probability threshold (0.5), multiple thresholds
were evaluated to increase recall.

Lower thresholds:
- Reduce False Negatives
- Increase False Positives (acceptable trade-off in medicine)

Threshold selection is treated as a **clinical operating point**, not a purely
statistical choice.

---

## 🌲 Advanced Models

### Random Forest
- Trained with class imbalance handling
- Threshold optimization applied

Results:
- Recall = **1.00** at low threshold
- False Negatives = **0**

Limitation:
- Over-sensitive model with high False Positive rate
- Considered less stable for deployment

Notebook:
- `notebooks/03_random_forest.ipynb`

---

### ⚡ XGBoost (Final Model ✅)
XGBoost was selected as the final model due to its balance between safety and stability.

Key techniques:
- Class imbalance handled via `scale_pos_weight`
- Decision threshold optimized for recall

Final performance:
- Threshold = **0.10**
- Recall = **0.895**
- False Negatives = **2**

Top important features:
- Serum Creatinine
- Ejection Fraction
- Age
- Serum Sodium

Notebook:
- `notebooks/04_xgboost.ipynb`

---

## ✅ Final Model Selection
The final selected model is **XGBoost** operating at a recall-optimized
threshold of **0.10**.

**Why XGBoost?**
- Significantly reduces False Negatives
- More stable and generalizable than Random Forest
- Aligns well with known clinical risk factors

This configuration provides the best trade-off between **clinical safety**
and **model robustness**.

---

## 📊 Model Comparison

| Model | Threshold | Recall | False Negatives |
|-----|---------|--------|----------------|
| Logistic Regression | 0.50 | 0.526 | 9 |
| Random Forest | 0.10 | 1.000 | 0 |
| **XGBoost (Final)** | **0.10** | **0.895** | **2** ✅ |

---

## 🩺 Medical Interpretation
The model’s most influential features are medically meaningful:
- **Serum Creatinine:** Indicator of renal dysfunction, strongly linked to heart failure prognosis
- **Ejection Fraction:** Direct measure of cardiac pumping efficiency
- **Serum Sodium:** Hyponatremia as a marker of advanced heart failure
- **Age:** Cumulative cardiovascular risk factor

This alignment increases trust and interpretability in a clinical setting.

---

## 📁 Project Structure
├── data/

│ └── raw/

│ └── heart_failure_clinical_records_dataset.csv

├── notebooks/

│ ├── 01_eda.ipynb

│ ├── 02_logistic_baseline.ipynb

│ ├── 03_random_forest.ipynb

│ └── 04_xgboost.ipynb

├── README.md

└── requirements.txt

---

## 🚀 Project Status
✅ Completed  
✅ Final model selected  
✅ Medical-aware justification provided  

This project is ready for **presentation, academic evaluation, or portfolio use**.