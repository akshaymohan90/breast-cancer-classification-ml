# breast-cancer-classification-ml
End-to-end machine learning classification project using Logistic Regression and Random Forest to predict malignant vs benign breast cancer tumors, with focus on evaluation metrics and real-world medical decision making.

# Breast Cancer Classification using Machine Learning

This project implements an end-to-end machine learning pipeline to classify breast tumors as **malignant or benign** using real-world medical data. The focus is not only on model accuracy, but also on **evaluation metrics, interpretability, and real-world decision making**, which are critical in healthcare applications.

## Project Overview

- Problem Type: Binary Classification
- Domain: Healthcare / Medical AI
- Dataset: Breast Cancer Wisconsin Dataset (scikit-learn)
- Total Samples: 569
- Features: 30 numerical features
- Target Variable:
  - 0 → Malignant
  - 1 → Benign

The goal is to build and compare classification models and select the most appropriate one based on medical risk considerations rather than accuracy alone.

## Models Used

- Logistic Regression (Baseline Model)
- Random Forest Classifier

## Results Summary

| Model | Accuracy |
|------|----------|
| Logistic Regression | ~96.5% |
| Random Forest | ~95.6% |

Both models achieved strong performance. However, Logistic Regression was selected as the preferred model due to slightly higher accuracy, comparable recall for malignant cases, and superior interpretability.
