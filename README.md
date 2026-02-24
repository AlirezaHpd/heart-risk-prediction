# ❤️ Heart Failure Risk Prediction (Medical-Aware ML)

## 📌 Project Overview
This project focuses on predicting the risk of mortality in patients with heart failure
using clinical data.

The primary goal is **not maximizing accuracy**, but designing a **recall-oriented,
medical-aware classification system** that minimizes **False Negatives**, which represent
high-risk patients incorrectly classified as low risk.

The project follows an end-to-end machine learning pipeline with explicit medical
decision-making and ethical considerations.

---

## 📊 Dataset
- **Source:** Heart Failure Clinical Records Dataset
- **Number of samples:** 299
- **Target variable:** `DEATH_EVENT`
  - `0` → Alive
  - `1` → Death
- **Features include:**
  - Demographic variables (age, sex)
  - Clinical measurements (ejection fraction, blood pressure)
  - Laboratory values (serum creatinine, serum sodium)

📁 Dataset location:  
`data/raw/heart_failure_clinical_records_dataset.csv`

---

## 🧪 Exploratory Data Analysis (EDA)
EDA was performed to understand:
- Class imbalance
- Feature distributions
- Relationships between clinical variables and mortality

Key observations:
- Moderate class imbalance
- Strong association between mortality and:
  - Low ejection fraction
  - Elevated serum creatinine

📓 Notebook:  
`notebooks/01_eda.ipynb`

---

## 🤖 Baseline Model — Logistic Regression
A Logistic Regression model was implemented as a baseline.

### Design choices:
- Feature scaling using `StandardScaler`
- Class imbalance handling via `class_weight="balanced"`

### Baseline performance:
- **Threshold = 0.50**
- **Recall ≈ 0.526**
- **False Negatives = 9**

📓 Notebook:  
`notebooks/02_logistic_baseline.ipynb`

This model served as a reference point for more advanced models.

---

## 🌲 Random Forest Model
A Random Forest classifier was trained to capture non-linear relationships.

### Key results:
- With aggressive threshold tuning:
  - **Recall reached 1.00**
  - **False Negatives = 0**

### Trade-off:
- High recall came at the cost of reduced stability and increased false positives.
- The model showed higher variance across thresholds, making it less suitable
  as a stable clinical decision-support system.

📓 Notebook:  
`notebooks/03_random_forest.ipynb`

---

## 🚀 Final Model — XGBoost
XGBoost was selected as the final model due to its superior balance between
high recall, stability, and interpretability.

### Model configuration:
- Low learning rate for stability
- Class imbalance handled via `scale_pos_weight`

### Baseline performance:
- **Threshold = 0.50**
- **Recall ≈ 0.526**

### Feature Importance (Gain-based):
Analysis of XGBoost feature importance revealed clinically meaningful drivers
of mortality risk:

- **Serum creatinine** — indicator of renal dysfunction, a well-established
  prognostic factor in heart failure patients.
- **Ejection fraction** — reflects cardiac pump efficiency and severity of
  systolic dysfunction.

These features were the strongest contributors to mortality risk prediction,
aligning with established cardiology knowledge and reinforcing the medical
plausibility of the model.

---

## 🎯 Threshold Optimization (Medical Decision)
In medical risk prediction, operating at the default threshold (0.50) is often inappropriate.

Thresholds were systematically evaluated to minimize False Negatives.

### Final operating point:
- **Model:** XGBoost
- **Threshold:** 0.10
- **Recall:** 0.895
- **False Negatives:** 2 patients

This threshold reflects a **clinical policy decision**, favoring patient safety
over precision.

This operating point is intentionally conservative and reflects real-world
clinical screening priorities rather than pure statistical optimization.

📓 Notebook:  
`notebooks/04_xgboost.ipynb`

---

## 📈 Advanced Evaluation
To ensure robust evaluation under class imbalance, the following were used:

- **Confusion Matrix**
- **ROC Curve** — overall discriminative ability
- **Precision–Recall Curve** — performance under imbalance

The Precision–Recall curve was particularly important due to the medical context.

---

## 🔍 Error Analysis — False Negatives
Despite recall optimization, the final model missed **2 high-risk patients**.

Detailed analysis showed:
- Borderline clinical values
- Absence of extreme risk markers
- Conflicting signals between cardiac and renal features

These cases represent **clinically ambiguous profiles** where algorithmic prediction
alone is insufficient.

In real-world deployment, such patients would require:
- Physician review
- Longitudinal monitoring
- Additional diagnostic context

---

## 🩺 Medical Interpretation
From a clinical perspective:
- False Negatives are the most dangerous errors
- The model is designed as an **early-warning or screening tool**
- It is **not a diagnostic system**

Key clinical drivers identified:
- **Serum creatinine** (renal dysfunction)
- **Ejection fraction** (cardiac pump efficiency)

These findings align with established cardiology knowledge and support the model’s
clinical plausibility.

---

## ⚠️ Limitations
This project has several important limitations:

- **Small dataset size (n = 299)**  
  Limits generalization and increases variance.

- **Static snapshot of patient data**  
  Temporal disease progression is not captured.

- **Limited feature space**  
  No medication history, comorbidities, imaging data, or physician notes.

- **Threshold sensitivity**  
  Performance depends on the chosen threshold, reflecting a medical policy choice.

- **Not for autonomous decision-making**  
  The model must not replace clinical judgment.

---

## 🧠 Ethical Considerations
Optimizing recall increases false positives, potentially leading to:
- Additional testing
- Increased patient anxiety

This trade-off was made explicitly to prioritize patient safety.

Any real-world deployment would require:
- Clinical validation
- Continuous monitoring
- Clear communication with healthcare professionals

---

## 📁 Project Structure
.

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

## 🏁 Final Note
This project demonstrates a **medical-aware machine learning pipeline**
that integrates statistical rigor, clinical reasoning, and ethical awareness.

Rather than blindly optimizing metrics, the system is designed around
real-world healthcare priorities, making it suitable for educational,
research, and portfolio use.

> ⚠️ Disclaimer:  
> This project is for educational and research purposes only and is not intended
> for direct clinical use without proper medical validation.
