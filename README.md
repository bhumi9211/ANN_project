# Customer Churn Prediction using Deep Learning

## 📌 Overview

This project focuses on predicting whether a customer is likely to **churn (leave the company)** using Deep Learning.

The project uses an Artificial Neural Network (ANN) built with **TensorFlow and Keras** to perform binary classification on customer data.

The goal is to help businesses identify customers who are at risk of leaving and take appropriate actions to improve customer retention.

---

## 🎯 Problem Statement

Customer churn is a major challenge for many businesses, especially in industries such as telecommunications, banking, and subscription-based services.

The objective of this project is to build a Deep Learning model that predicts:

- `0` → Customer will stay
- `1` → Customer will churn

This is a **Binary Classification** problem.

---

## 📊 Dataset

The project uses a customer churn dataset containing information about customers and their service usage.

Some of the features include:

- CustomerId
- Gender
- Surname
- CreditScore
- Geography
- Tenure
- Age
- Balance
- NumOfProducts
- HasCrCard
- IsActiveMember
- EstimatedSalary
- Exited

### Target Variable

`Churn`

- `No` → Customer stays
- `Yes` → Customer churns

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow
- Keras
- TensorBoard
- Jupyter Notebook

---

## 🧠 Machine Learning / Deep Learning Concepts

The following concepts are covered in this project:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Handling Missing Values
- Encoding Categorical Variables
- Feature Scaling
- Train-Test Split
- Artificial Neural Networks (ANN)
- Dense Layers
- ReLU Activation Function
- Sigmoid Activation Function
- Binary Cross-Entropy Loss
- Adam Optimizer
- Epochs
- Batch Size
- Dropout
- Early Stopping
- Hyperparameter Tuning
- KerasClassifier
- GridSearchCV / RandomizedSearchCV
- TensorBoard
- Model Evaluation

---

## 🏗️ Model Architecture

The Artificial Neural Network consists of:

```text
Input Layer
     ↓
Dense Layer + ReLU
     ↓
Dense Layer + ReLU
     ↓
Dropout Layer
     ↓
Output Layer + Sigmoid