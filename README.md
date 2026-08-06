# Payments & Transaction Services CA1 — Data Analysis

> *Section 1: Crypto Enforcement Fines EDA & Decision Tree | Section 2: Credit Risk Analysis with ML & DNNs*

**Payments and Transaction Services (H9PTS) — National College of Ireland**  
**Author:** Fahad Abdul Latheef (24322865) | **MSc FinTech**

---

## 📌 Overview

This assessment covers two independent data analysis tasks for the H9PTS module:

| Section | Dataset | Task |
|---------|---------|------|
| Section 1 | Crypto Enforcement Fines Database | Exploratory Data Analysis + Decision Tree Classification |
| Section 2 | ULB Credit Card Fraud / Credit Risk | Machine Learning & Deep Neural Network Analysis |

---

## 📊 Section 1: Crypto Enforcement Fines EDA

**Dataset:** `DataCryptoFines_Updated.csv` — a curated database of cryptocurrency enforcement actions by global regulators.

### Objectives
- Explore the distribution of fines across jurisdictions, violation types, and time periods
- Identify trends in crypto regulatory enforcement activity
- Build a Decision Tree classifier to predict fine categories

### Key Analyses
- Temporal trend analysis of enforcement actions (2009–2024)
- Jurisdiction breakdown: US, EU, UK regulatory bodies
- Violation type frequency: AML, market manipulation, unlicensed activity
- Feature importance via Decision Tree (CART algorithm)

### Files
- `CA1_Section1_CryptoFines.ipynb` — Full EDA and Decision Tree notebook
- `DataCryptoFines_Updated.csv` — Source dataset

---

## 🤖 Section 2: Credit Risk Analysis (ML & DNNs)

**Dataset:** ULB Credit Card Fraud / Credit Risk dataset

### Objectives
- Apply classical ML models and deep neural networks to credit risk classification
- Compare model performance across accuracy, precision, recall, and F1
- Address class imbalance in financial fraud/risk datasets

### Models Applied
- Logistic Regression (baseline)
- Random Forest
- XGBoost
- Deep Neural Network (Keras/TensorFlow)

### Key Techniques
- Class imbalance handling (SMOTE / class weighting)
- Feature scaling and preprocessing pipelines
- ROC-AUC evaluation and confusion matrix analysis
- DNN architecture optimisation (dropout, batch normalisation)

### Files
- `CA1_Section2_CreditRisk.ipynb` — Full ML & DNN analysis notebook

---

## 🛠️ Tech Stack

| Component | Tools |
|-----------|-------|
| Data manipulation | pandas, NumPy |
| Visualisation | matplotlib, seaborn |
| ML models | scikit-learn (Decision Tree, Logistic Regression, Random Forest) |
| Boosting | XGBoost |
| Deep learning | TensorFlow/Keras |
| Class balancing | imbalanced-learn (SMOTE) |
| Environment | Google Colaboratory, Python 3.10 |

---

## 📁 Repository Structure

```
├── CA1_Section1_CryptoFines.ipynb    # Section 1: EDA & Decision Tree
├── CA1_Section2_CreditRisk.ipynb     # Section 2: ML & DNN analysis
├── DataCryptoFines_Updated.csv       # Crypto fines dataset
└── Payments_CA1_Report.pdf           # Full written report
```

---

## 📄 License

Academic project — National College of Ireland, MSc FinTech H9PTS module.
