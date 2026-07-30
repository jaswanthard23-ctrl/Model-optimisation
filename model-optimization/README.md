Name: Jaswanth P Jayaprakash  
MUID: jaswanthpjayaprakash@mulearn 


 📌 Project Overview
This project focuses on predicting customer churn using machine learning classifiers on the Customer Churn Dataset. We built a baseline Random Forest model, optimized its hyperparameters to boost predictive capability, and evaluated feature importance to derive business retention strategies.


 🛠️ Optimization Strategy
1. Preprocessing Pipeline:
    Scaled numerical features (`Age`, `Total Spend`, `Support Calls`, `Payment Delay`, `Tenure`, `Usage Frequency`, `Last Interaction`) using `StandardScaler`.
    Encoded categorical features (`Contract Length`, `Gender`) using `OneHotEncoder`.
2. Model Optimization:
   Baseline:`RandomForestClassifier` (`n_estimators=50`, `max_depth=8`).
   Optimized Model: `RandomForestClassifier` (`n_estimators=100`, `max_depth=12`, `min_samples_split=5`, `class_weight='balanced'`).



📊 Performance Comparison

| Model Metric | Baseline Model | Optimized Model |

Accuracy| 99.00% |99.00%|
Precision (Class 1.0) | 1.00 |1.00|
Recall (Class 1.0)| 0.98 |0.99 (+1.0%)|
F1-Score (Class 1.0) | 0.99 |0.99|
ROC-AUC Score | 0.9996 |1.0000 (+0.04%)|


💡 Key Drivers of Customer Churn
Based on feature importance analysis, the top factors driving churn are:

1. Support Calls:Primary factor (~30% importance). Frequent customer service calls strongly signal dissatisfaction before cancellation.
2. Total Spend:High account expenditure influences churn likelihood, indicating pricing sensitivity.
3. Contract Length (Monthly):Customers on monthly subscriptions churn at a significantly higher rate than long-term plan holders.
4. Age & Payment Delay: Older demographics and recurring payment delays are strong secondary predictors.

[Top 10 Key Factors Influencing Customer Churn](feature_importance.png)


🎯 Business Recommendations
Proactive Support Resolution:** Set up automated flags for accounts exceeding 3 support calls to trigger direct outreach from customer success teams.
Contract Incentives:Offer discounts or loyalty perks to convert high-risk monthly subscribers to quarterly or annual contracts.
Early Payment Reminders:Send proactive automated billing reminders for users experiencing payment delays.


📁 Repository Contents
* `model_optimization.ipynb`: Full implementation notebook.
* `README.md`: Project summary and analytical findings.
* `feature_importance.png`: Visual plot of primary churn drivers.
