# Diabetes Prediction

A beginner-friendly Machine Learning project to predict whether a person is diabetic or not based on medical data.
It includes data preprocessing, EDA, model training, and Flask/FastAPI inference examples.

# Table of Contents

Overview
Features
Dataset
How It Works

# Overview

This project uses machine learning algorithms to predict diabetes based on health parameters like glucose level, BMI, blood pressure, etc.
The pipeline includes:

Data preprocessing (handling missing values, scaling)
Exploratory Data Analysis (visual insights)
Model training and evaluation
Deployment via Flask/FastAPI

# Features

Data cleaning and feature scaling
Exploratory data visualization
Model comparison: Logistic Regression, Random Forest, XGBoost
Evaluation metrics: Accuracy, F1-score, ROC-AUC
Save & load trained models using joblib
Flask/FastAPI API for real-time predictions

# Dataset

The project uses the Pima Indians Diabetes Dataset, available on Kaggle and UCI ML Repository.

Feature	Description
Pregnancies	Number of times pregnant
Glucose	Plasma glucose concentration
BloodPressure	Diastolic blood pressure (mm Hg)
SkinThickness	Triceps skin fold thickness (mm)
Insulin	2-Hour serum insulin (mu U/ml)
BMI	Body mass index
DiabetesPedigreeFunction	Diabetes heredity function
Age	Age in years
Outcome	1 → Diabetic, 0 → Non-diabetic

# How It Works

 # Preprocessing

Handle zero/NaN values in key columns
Scale features using StandardScaler
Split dataset (80% train, 20% test)

 # Models

Logistic Regression — interpretable baseline
Random Forest — feature importance & nonlinearity
XGBoost (optional) — gradient boosting for better performance

 # Evaluation

Metrics used:
Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
