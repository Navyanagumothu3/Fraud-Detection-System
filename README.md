Fraud Detection System

Overview

This project implements a real-time fraud detection system for financial transactions using Python and Scikit-learn. The system predicts fraudulent transactions and provides an API endpoint for integration with backend applications.

Features

Built an ML model for detecting fraud in financial transactions.

Applied feature engineering and preprocessing for accurate predictions.

Integrated the model with Flask APIs for real-time prediction.

Evaluated the model using Accuracy and ROC-AUC metrics.

Dataset

Credit Card Fraud Detection dataset (Kaggle)

Contains anonymized features (V1–V28), Amount, and the target column Class (0 = non-fraud, 1 = fraud).

Dataset Link

Model Evaluation

Accuracy: 0.9991

ROC-AUC: 0.96

Technologies Used

Python 3.x

Pandas, Numpy

Scikit-learn

Flask

Joblib

API

/predict endpoint for real-time fraud prediction.

Accepts JSON input with transaction features and returns the fraud probability.
