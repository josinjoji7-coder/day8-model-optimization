## Customer Churn Prediction - Model Optimization
Josin Joji
MUID: josinjoji@mulearn
### Project Summary

This project focuses on improving a customer churn prediction model through optimization. 
The goal is to build a baseline classification model, optimize the model using hyperparameter tuning, compare model performance, and analyse the factors that influence customer churn.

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

Random Forest Classifier was used to improve the baseline model performance.
Hyperparameter optimization was performed using RandomizedSearchCV.
RandomizedSearchCV tested different combinations of Random Forest parameters and selected the best-performing combination.

The parameters optimized were:
- Number of estimators
- Maximum depth
- Minimum samples split
- Minimum samples leaf

The optimized Random Forest model was then compared with the baseline Logistic Regression and original Random Forest model.

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---|---|---|---|
| Logistic Regression (Baseline) | 0.850432 | 0.881335 | 0.851449 | 0.866134 |
| Random Forest | 0.999682 | 0.999960 | 0.999481 | 0.999721 |
| Optimized Random Forest (RandomizedSearchCV) | 0.999716 | 0.999960 | 0.999541 | 0.999750 |

### Importance Observation and Findings

- Support Calls is the most important feature, indicating that frequent customer issues may increase churn probability.
- Total Spend influences churn behaviour, as changes in customer spending patterns can indicate reduced engagement.
- Age contributes to churn prediction, showing that different customer groups may have different retention needs.
- Payment Delay affects churn risk, as customers with payment issues may be more likely to leave.
- Contract Length also influences customer retention.

## Model Improvements

- The baseline Logistic Regression model achieved an accuracy of approximately 85%.
- Random Forest significantly improved performance with an accuracy of 99.96%.
- RandomizedSearchCV optimization further improved the Random Forest model performance.
- The optimized Random Forest achieved the best overall performance with the highest accuracy and F1 Score.
  
### Final Conclusion

The project successfully improved the customer churn prediction model by comparing a baseline Logistic Regression model with Random Forest-based models.
RandomizedSearchCV was used for hyperparameter optimization, which helped identify the best Random Forest configuration.
The Optimized Random Forest model achieved the best performance with an accuracy of 99.97% and was selected as the final model.
The analysis identified Support Calls, Total Spend, Age, Payment Delay, and Contract Length as the major factors influencing customer churn.
These insights can help businesses identify customers at risk of leaving and develop better customer retention strategies.
