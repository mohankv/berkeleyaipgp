# Berkeley's Post Graduate Program in AI and Machine Learning
## Capstone Assignment
**Module 20.1: Initial Report and Exploratory Data Analysis (EDA)**
### Module 20 Objective
This notebook performs the required multi-table data ingestion, data-quality assessment, cleaning, provider-level feature engineering, outlier analysis, exploratory visualization, and baseline supervised classification. Logistic Regression is used as the initial interpretable baseline.

# Project Name: ClaimShield
## Predictive Healthcare FWA Risk Analysis and Explainable Claims Review Prioritization

## Research Question
How can a health insurance company combine supervised classification, unsupervised anomaly detection, and explainable AI on multi-source healthcare claims data to accurately rank providers by potential Fraud, Waste, and Abuse (FWA) risk and generate transparent evidence for human clinical review prior to reimbursement? Can provider-level billing, reimbursement, utilization, diagnosis, procedure, and beneficiary characteristics be used to identify healthcare providers with elevated potential Fraud, Waste, and Abuse (FWA) risk and prioritize them for human review?

## Responsible-Use Statement
`PotentialFraud` is a dataset-provided risk label. Model output indicates review priority and must not be interpreted as proof of fraud or used as the sole basis for payment denial, provider sanction, or other adverse action.

## Section 10 — Findings, Limitations, and Next Steps

### Initial Findings
* **Severe Class Imbalance Confirmed:** Across **5,410 providers** (558,211 total claims), **506 (9.35%)** carry the elevated potential FWA risk label while **4,904 (90.65%)** represent standard billing behavior (`0.0933` positive prevalence in the `n = 1,082` stratified test set).
* **Outlier & Correlation Signals:** Retaining IQR outliers proved critical—**633 providers (11.70%)** exceeded the `$207,222.50` upper IQR threshold for `total_reimbursed`, and the engineered `reimbursement_iqr_outlier` flag achieved the strongest correlation with `TargetRisk` (`r = 0.582`), followed by `total_reimbursed` (`r = 0.576`), `total_deductible` (`r = 0.532`), and `inpatient_claims` (`r = 0.525`).
* **Baseline Model Performance (Class-Weighted Logistic Regression Pipeline):** Evaluated on an 80/20 stratified holdout test set (`n = 1,082` providers) at the default `0.50` probability threshold:
  * **PR-AUC:** `0.7677` (an **8.2x lift** over the `0.0933` random baseline)
  * **ROC-AUC:** `0.9627`
  * **Elevated Risk Class Metrics:** Recall = `0.9010` (capturing **91 of 101** elevated-risk providers; 10 false negatives), Precision = `0.4081` (132 false positives), F1-Score = `0.5617` (Overall Accuracy = `87%`)
* **Baseline Feature Drivers:** Standardized coefficients indicate that high `outpatient_claims` (`+0.8426`), `total_claims` (`+0.8353`), `reimbursed_per_beneficiary` (`+0.8351`), and `total_reimbursed` (`+0.7334`) drive elevated risk scores, whereas higher `unique_beneficiaries` (`-0.8233`) and `median_reimbursed` (`-1.1228`) moderate risk—highlighting high per-patient billing intensity as a primary indicator.
* **Metric Rationale:** **PR-AUC** was prioritized over overall accuracy because under severe class imbalance (`9.35%` positive rate), accuracy alone is misleading. PR-AUC measures audit hit rate (precision) across sensitivity levels (recall) for human review prioritization.


### Note:
The project remains a human-review prioritization solution, not an automated fraud determination system.