📊 Credit Risk – Loan Default Prediction

🔍 Overview

Built an interpretable credit risk model to predict the probability of loan default using historical borrower data.
The project focuses on real-world banking practices, emphasizing model explainability, risk stability, and regulatory alignment.

🎯 Objective

To help financial institutions:

Identify high-risk borrowers early

Reduce potential NPAs

Support risk-based loan approval decisions

🧠 Approach

Used Logistic Regression to estimate Probability of Default (PD)

Handled class imbalance using class_weight='balanced'

Removed interest rate to prevent multicollinearity and data leakage

Converted DTI buckets into numeric midpoints to preserve risk ordering

Standardized features for stable coefficient interpretation

📈 Model Performance

Cross-validated ROC-AUC: ~ 70%

Evaluation focused on ROC-AUC and Recall

Model showed stable performance across folds

AUC ~70% is a realistic and acceptable benchmark for interpretable credit risk models.

📊 Key Insights

Higher DTI and loan amount increase default risk

Better credit grades and higher income reduce default risk

Model coefficients aligned with business intuition

🏦 Business Value

Enables early risk identification

Supports transparent and explainable credit decisions

Suitable for regulated banking environments

🧰 Tech Stack

Python | Pandas | NumPy | Scikit-learn | Matplotlib | Jupyter Notebook

⭐ Key Takeaway


This project demonstrates practical credit risk modeling with a strong balance between predictive power and interpretability, aligned with real-world banking standards.


