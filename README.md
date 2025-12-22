**CREDIT-RISK-LOAN-DEFAULT-PREDICTION**

🎯 **Problem Statement**

Managing credit risk is critical for banks to maintain healthy loan portfolios. This project addresses the challenge of predicting borrower default risk before loan approval by analyzing customer demographics, credit behavior, and financial characteristics.

🧠 **Solution Approach**

An interpretable Logistic Regression model was built to estimate the Probability of Default (PD) for each borrower.
The focus was on balancing predictive performance, explainability, and regulatory suitability for real-world banking use cases.

🔍 **Key Data Observations & Handling**

- Class imbalance (few defaults) handled using class_weight='balanced'
- High correlation between interest rate and sub-grade
  - Interest rate removed to prevent multicollinearity and data leakage
- DTI provided as buckets
  - Converted to numeric midpoints to preserve monotonic risk behavior
- Higher DTI buckets had zero observations, reflecting underwriting cut-offs

🛠️ **Modeling Steps**

- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering and selection
- Handling class imbalance
- Feature scaling using StandardScaler
- Logistic Regression model training
- Model evaluation using ROC-AUC and Recall
- Cross-validation for performance stability
- Feature importance interpretation using coefficients

📈 **Model Performance**

- Cross-validated ROC-AUC: ~ 70%
- Evaluation emphasized ROC-AUC and Recall over accuracy
- Model showed stable performance across folds
- AUC ~70% is a realistic benchmark for interpretable credit risk models in banking.

📊 **Feature Importance & Interpretability**

- Logistic regression coefficients were analyzed to identify key risk drivers
- Positive coefficients → increase default risk (e.g., higher DTI, loan amount)
- Negative coefficients → reduce default risk (e.g., better credit grade, higher income)
- Feature behavior aligned with real-world credit risk intuition

🏦**Business Impact**

- Enables early identification of high-risk borrowers
- Supports risk-based loan approval decisions
- Improves portfolio quality and reduces potential NPAs
- Provides transparent and explainable insights for stakeholders

🧰 **Tools & Technologies**

- Python: Pandas, NumPy, Scikit-learn
- Modeling: Logistic Regression
- Evaluation: ROC-AUC, Cross-Validation
- Visualization: Matplotlib, Seaborn
- Environment: Jupyter Notebook

⭐ **Key Takeaway**

This project demonstrates practical credit risk modeling with a strong balance between predictive power and interpretability, aligned with real-world banking standards.




