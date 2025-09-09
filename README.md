Credit Limit Optimization

📌 Overview

This project focuses on optimizing credit limits for customers using historical repayment and billing data.
By analyzing demographic, repayment, and utilization patterns, we build machine learning models to recommend optimal credit limits while minimizing default risk.

📂 Dataset

The dataset contains 30,000 credit card customers with:

Demographics: Age, Gender, Education, Marriage

Credit info: Credit limit, bill amounts, payment amounts

Repayment history: PAY_0 to PAY_6

Target: default (1 = default, 0 = no default)

⚙️ Approach

Feature Engineering: Utilization ratio, repayment behavior, payment-to-bill ratio

Models: Logistic Regression (interpretable) & XGBoost (high-performance)

Metrics: AUC, KS Statistic, F1 Score, threshold-based credit approval rules

🚀 Results
Model	                  AUC	  KS   Best Threshold	F1
Logistic Regression:	0.991	0.981	0.495	0.860
XGBoost	:             0.992	0.981	0.068	0.860

✅ Both models achieved excellent predictive performance, enabling data-driven credit limit recommendations.

💡 Key Insights

Higher utilization ratios and recent payment delays are strong indicators of default risk.

Customers with lower credit limits and younger age tend to be riskier.

Models can suggest optimal credit limits that maximize approval while controlling for potential defaults.

Payment-to-bill ratios help distinguish safe vs risky customers for credit adjustments.

🛠️ Tech Stack

Python (pandas, numpy, matplotlib, seaborn)

Scikit-learn (Logistic Regression, metrics)

XGBoost

SHAP (model interpretability)

👩‍💻 Author

Samiya Mehnaz

Data Science & ML Projects

LinkedIn: www.linkedin.com/in/samiya-mehnaz-ba9389107

GitHub: [Your GitHub]

✨ End-to-end project demonstrating data preprocessing, feature engineering, modeling, and credit limit recommendations for a risk-aware lending strategy.
