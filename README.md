## Customer Churn Prediction - Model Optimization
Josin Joji
MUID: josinjoji@mulearn
### Project Summary

This project focuses on improving a customer churn prediction model through optimization. 
The goal is to build a baseline classification model, optimize the model, compare the performance of both models, and analyse the factors that influence customer churn.
The project helps understand customer behaviour and provides insights that can help businesses take actions to improve customer retention.

### Approach Followed

1. Data Pre-processing

The following pre-processing steps were performed:

- Loaded and explored the dataset.
- Checked for missing values and duplicate records.
- Removed Customer ID as it is only an identifier and does not contribute to prediction.
- Converted categorical features into numerical format using Label Encoding.
- Split the dataset into training and testing sets.

2. Baseline Model

A Logistic Regression model was used as the baseline classification model.

The baseline model was evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score

3. Model Optimization

Random Forest Classifier was used to improve the model performance.

The model was optimized by tuning parameters such as:

- Number of estimators
- Maximum depth
- Minimum samples split
- Minimum samples leaf

The optimized model was then compared with the baseline model.

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression (Baseline) | 0.830602 | 0.814141 | 0.831141 | 0.822553 |
| Random Forest | 0.999456 | 0.999835 | 0.999013 | 0.999424 |
| Optimized Random Forest | 0.998058 | 1.000000 | 0.995890 | 0.997941 |

### Importance Observation and Findings

- Payment Delay is the most important factor affecting customer churn. Customers with frequent payment delays are more likely to leave.
- Support Calls strongly influence churn, indicating that customer issues and dissatisfaction can increase churn probability.
- Tenure affects customer retention, as customer relationship duration plays an important role.
- Usage Frequency is also an important factor, where lower engagement may lead to higher churn risk.

### Model Improvements

- The baseline Logistic Regression model achieved an accuracy of approximately 83%.
- Random Forest improved the performance significantly and achieved an accuracy of 99.95%.
- The optimized Random Forest model also performed well but did not improve over the original Random Forest model.
- Random Forest was selected as the final model because it achieved the best overall performance.

### Final Conclusion
The project successfully improved the customer churn prediction model by comparing a baseline Logistic Regression model with Random Forest-based models.
The Random Forest model provided the best performance with an accuracy of 99.95% and was selected as the final model.
The analysis identified Payment Delay, Support Calls, Tenure, and Usage Frequency as the major factors influencing customer churn. 
These insights can help businesses identify high-risk customers and improve customer retention strategies.
