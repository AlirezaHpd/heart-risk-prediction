# Heart Failure Risk Prediction

## 📌 Project Overview
## 📊 Dataset
## 🧪 Exploratory Data Analysis (EDA)
## 🤖 Baseline Model: Logistic Regression
## 🎯 Evaluation Strategy
## 🔧 Threshold Optimization
## 📁 Project Structure
## 🚀 Next Steps

## 📌 Project Overview
This project aims to predict the risk of heart failure mortality using clinical patient data.
The primary objective is to build a **recall-oriented medical classification model**, minimizing
False Negatives, which are critical in healthcare decision-making.

## 📊 Dataset
- Source: Heart Failure Clinical Records Dataset
- Number of samples: 299
- Target variable: `DEATH_EVENT` (0 = Alive, 1 = Death)
- Features include demographic, clinical, and laboratory measurements.

## 🧪 Exploratory Data Analysis (EDA)
Initial EDA was performed to understand:
- Class imbalance
- Feature distributions
- Correlations with the target variable

Notebook:
- `notebooks/01_eda.ipynb`

## 🤖 Baseline Model: Logistic Regression
A Logistic Regression model was implemented as the baseline classifier.
Key design choices:
- Feature scaling using `StandardScaler`
- Class imbalance handling via `class_weight='balanced'`

## 🎯 Evaluation Strategy
Given the medical context, **Recall for the positive class (DEATH_EVENT = 1)** is prioritized
over accuracy. Missing a true patient at risk (False Negative) is considered more harmful
than a False Positive.

## 🔧 Threshold Optimization
Instead of using the default probability threshold (0.5), multiple thresholds were evaluated
to improve recall performance.

Baseline recall at threshold = 0.5:
- Recall ≈ 52.6%

Lower thresholds significantly improve recall, at the cost of increased false positives.
This trade-off is explicitly considered as a medical decision.

## 📁 Project Structure
.
├── data/
│   └── raw/
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_logistic_baseline.ipynb
├── README.md
└── requirements.txt

## 🚀 Next Steps
- Implement Random Forest classifier
- Implement XGBoost classifier
- Compare models based on Recall and False Negatives
- Select final model suitable for medical risk prediction
