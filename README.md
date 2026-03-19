Fraud Detection System

Overview

This project implements a real-time fraud detection system for financial transactions using Python and Scikit-learn. It predicts fraudulent transactions and provides an API endpoint for integration with backend applications.

Features

Fraud Detection Model: Built an ML model to identify fraudulent transactions.
Feature Engineering: Applied preprocessing and feature scaling for better prediction accuracy.
API Integration: Exposed /predict endpoint via Flask for real-time predictions.
Evaluation Metrics: Assessed model performance using Accuracy and ROC-AUC.

Dataset

Dataset: Credit Card Fraud Detection dataset from Kaggle.
Description: Contains anonymized features (V1–V28), Amount, and the target column Class (0 = non-fraud, 1 = fraud).
Link: Credit Card Fraud Detection Dataset

Model Evaluation

Accuracy: 0.9991
ROC-AUC: 0.96

Technologies Used

Python 3.x
Pandas, NumPy
Scikit-learn
Flask
Joblib

API

Endpoint: /predict
Description: Accepts transaction features in JSON format and returns the fraud probability along with prediction (0 = non-fraud, 1 = fraud).
Endpoint: /predict

Description: Accepts transaction features in JSON format and returns the fraud probability along with prediction (0 = non-fraud, 1 = fraud).
