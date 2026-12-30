## Telco Customer Churn Prediction Using Machine Learning

## Overview
This project investigates customer churn in the telecommunications industry using exploratory data analysis and supervised machine learning. The objective is to identify churn-related patterns, develop predictive classification models, and generate actionable insights to support customer retention strategies
The analysis was conducted using the IBM Telco Customer Churn dataset, containing 7,043 customer records. Dataset source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## Business Problem
Customer churn represents a significant challenge for telecommunications companies because losing existing customers can reduce recurring revenue and increase customer acquisition requirements.

This project addresses the following business question:
How can historical customer data and machine learning be used to identify customers at risk of churn, understand the factors associated with customer attrition, and support targeted retention strategies?

## Methodology
The project followed a structured machine learning workflow:
- Data exploration and quality assessment.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- Feature preparation and encoding.
- Stratified train-test splitting.
- Logistic Regression, Decision Tree, and Random Forest development.
- Hyperparameter optimization using GridSearchCV.
- Model evaluation using classification metrics.
- Feature importance analysis.
- Customer churn risk segmentation.
- Development of potential retention recommendations.

## Key Findings
- The exploratory analysis identified an overall churn rate of 26.54%.
- Customer tenure emerged as the strongest predictor of churn, followed by contract type and internet service.
- Customers with short tenure, month-to-month contracts, and fiber optic internet subscriptions exhibited elevated churn rates.
- Additional churn-related patterns were observed among customers without technical support or online security and those using electronic check payments.

## Machine Learning Results
Three classification algorithms were evaluated: Logistic Regression, Decision Tree, and Random Forest.
Logistic Regression was selected as the best-performing model. The model demonstrated good discriminatory performance and identified approximately 79% of customers who churned. Its moderate precision highlights the importance of balancing churn detection against unnecessary retention campaign expenditure.

## Business Insights
The findings suggest that telecommunications providers could benefit from:
- Strengthening customer onboarding and early engagement.
- Investigating churn among month-to-month contract customers.
- Improving customer experiences among fiber optic subscribers.
- Evaluating technical support and online security services.
- Implementing risk-based customer retention strategies.
  
## Tools used:
- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Author
Cardeal Victor Foutinho





