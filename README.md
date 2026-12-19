# Credit Default Risk Modelling and Crypto Enforcement Fines

Two separate analyses from the same assignment. Solo project, MSc FinTech, National College of Ireland, July 2026.

## 1. Credit card default risk and IFRS 9

**Question:** which customers are likely to default next month, and can the predicted probability be used for provisioning?

**Data:** 30,000 credit card customers in Taiwan (public UCI dataset), with a 22% default rate.

**Method:** five models, 5-fold stratified cross-validation and balanced class weights.

| Model | Test ROC-AUC |
|---|---|
| Random Forest | 0.777 |
| XGBoost | 0.776 |
| Neural network | 0.772 |
| SVM (trained on a subsample) | 0.748 |
| Logistic regression | 0.727 |

**Findings**

- Random Forest led, with a PR-AUC of 0.56 against a 22% base rate. The neural network did no better than the tree models.
- A recent late payment was by far the strongest warning sign (SHAP).
- Default rates fell from 31.8% in the lowest credit limit band to 13.8% in the highest.
- The cut-off was set at 0.35, because a missed defaulter costs more than a false alarm. Calibration was checked (Brier score 0.161).

**Limit:** the default probability (PD) is one input to the IFRS 9 expected credit loss formula, PD x LGD x EAD. LGD and EAD were not modelled here.

## 2. Crypto enforcement fines

**Question:** what drives the size of crypto enforcement fines, and can they be predicted?

**Data:** 112 enforcement cases from May 2015 to December 2025. The first 102 were provided with the assignment. I researched and added the 10 most recent. Most were brought by US regulators (lead regulator: SEC 63, DOJ 19, CFTC 16, others 14).

**Findings**

- Disclosed fines total USD 19.7 billion, but a few cases dominate, led by Celsius, Binance and Terraform. The median is USD 0.48 million and the mean is USD 175.5 million.
- The exact size of a fine could not be predicted from the case features.
- A decision tree that sorts cases into four severity levels reached 50% accuracy on 28 test cases. Always picking the most common level would score 36%, so this is a modest improvement.

## Files

| File | Contents |
|---|---|
| `CA1_Section2_CreditRisk.ipynb` | Credit default models |
| `CA1_Section1_CryptoFines.ipynb` | Crypto fines analysis |
| `DataCryptoFines_Updated.csv` | The 112 cases (row 104 is a divider before the 10 added cases) |
| `Payments_CA1_Report_p4-11.pdf` | Written report |

The credit data is the UCI "Default of Credit Card Clients" dataset. Download it as `default_of_credit_card_clients.csv` to run the notebook.

**Tools:** Python, pandas, scikit-learn, XGBoost, TensorFlow/Keras, SHAP
