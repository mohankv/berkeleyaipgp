# Bank Marketing Campaign - Comparing Classification Models

## Project Overview

This project uses machine learning to predict whether bank customers will subscribe to a term deposit after a telephone marketing campaign.

## Dataset

The dataset comes from the UCI Machine Learning Repository.

Records: 45,211
Features: 16 original input features
Target: Customer subscription (Yes/No)

Dataset: https://archive.ics.uci.edu/dataset/222/bank+marketing

## Models Compared
Logistic Regression
Decision Tree
K-Nearest Neighbors (KNN)
Support Vector Machine (SVM)

## Key Findings

The Decision Tree achieved the best test F1-score of 36.38% and recall of 51.70%.

KNN achieved an F1-score of 35.01%.

Logistic Regression achieved the highest accuracy of 89.35%.

## Business Recommendations
Focus marketing efforts on customers more likely to subscribe.
Consider previous campaign results when selecting customers.
Reduce unnecessary repeated customer contacts.
Continue improving the model to identify more potential subscribers.
Tools Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
Project Notebook

See bank_marketing_analysis.ipynb for the complete analysis, visualizations, model training, evaluation, and recommendations.