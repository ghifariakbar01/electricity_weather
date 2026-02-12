## Electricity Weather 
Continuing the Chocolate Sales notebook, which focuses on Regression, in this notebook I try to apply Classification method. Using dataset which consisted of electricity and weather datas from 2006 - 2010, I try to predict whether a electricity consumption can classified as high or not. The dataset I am using is
https://www.kaggle.com/datasets/sudhirsingh27/electricity-consumption-based-on-weather-data

### Engineered Features
- 29 new columns

### Feature Selection Methods 
- mutual_info_regression
- SelectKBest
- Feature Importance
- Coefficient

### Accuracy Analysis
This table show model performance before and after training.


| Precision | Recall | F1 | Accuracy
| -------- | -------- | -------- | -------- |
| -------- | -------- | -------- | 0.53 |
| 0.72 | 0.82 | 0.77 | 0.74 |


![ROC/AUC graph of the RandomForstClassifier model](plots/roc+auc.png)
