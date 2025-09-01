# Classification_Machine_Learning_Project-Bank_Marketing_Campaign
This project is a documentation, which shows the full process of model building using supervised machine learning classification to predict which bank customers are most likely to subscribe to a term deposit (maximizing recall).

## Business Question

1. **Can I Predict Customer Conversion?**  
   I will build a classification model to predict whether a customer will subscribe to a term deposit. Then I’ll evaluate the model’s performance to ensure it can effectively guide the sales team in prioritizing leads.

2. **Who Are My Most Valuable Prospects?**  
   Using Exploratory Data Analysis (EDA) and feature importance from the predictive model, I will identify the customer attributes most influential in predicting a deposit. I’ll explore questions such as:  
   - Which demographic groups (e.g., age, job) are most receptive?  
   - How do financial factors (e.g., balance, loan, housing) correlate with conversion?  
   - What campaign‑specific factors (e.g., contact type, month) are most effective?

#### Model Comparison Result

Performance Metrics Overview
The table below summarizes the key performance metrics for the identifying the 'Deposit' class 1 (customers who said 'yes' and subscribed to the term deposit) across the three tuned models.

| Metric (for 'Deposit' class) | Tuned Logistic Regression | Tuned Random Forest | Tuned XGBoost |
|------------------------------|---------------------------|---------------------|---------------|
| **Recall (Primary Goal)**    | 0.69                      | 0.61                | 0.61          |
| **Best CV Recall Score**     | 0.6632                    | 0.6317              | 0.6290        |
| **Precision**                | 0.68                      | 0.71                | 0.68          |
| **F1-Score**                 | 0.68                      | 0.66                | 0.65          |
| **Overall Accuracy**         | 0.70                      | 0.70                | 0.68          |

A lower number of False Negatives is the most direct indicator of higher recall.

| Metric           | Tuned Logistic Regression | Tuned Random Forest | Tuned XGBoost |
|------------------|---------------------------|---------------------|---------------|
| **True Positives**  | 514                       | 455                 | 457           |
| **False Negatives** | 232                       | 291                 | 289           |
| **False Positives** | 241                       | 184                 | 211           |
| **True Negatives**  | 574                       | 631                 | 604           |


