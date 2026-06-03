# MediSure AI – Health Insurance Cost Predictor

## About the Project

This project predicts the estimated medical insurance cost of a customer based on factors such as age, gender, BMI, number of children, smoking habits, and region.

The objective of this project is to understand how machine learning can be used to estimate health insurance expenses and help users get a quick prediction based on their personal information.

The prediction model was trained using a medical insurance dataset and deployed through a Flask web application with a custom user interface.

---

## Features

- User-friendly web interface
- Real-time insurance cost prediction
- Machine Learning based prediction model
- Health risk factor analysis through customer inputs
- Responsive modern UI
- Flask-based deployment

---

## Technologies Used

- Python
- Flask
- Pandas
- NumPy
- Scikit-Learn
- HTML
- CSS
- JavaScript

---

## Machine Learning Model

Several regression algorithms were tested during development. After comparing their performance, the Random Forest Regressor produced the most accurate results and was selected for deployment.

Model Performance:

- Training Accuracy (R² Score): 88.5%
- Testing Accuracy (R² Score): 87.8%

---

## Input Parameters

The prediction is based on:

- Age
- Gender
- BMI
- Number of Children
- Smoking Status
- Region

---

## Dataset

The dataset used for training contains medical insurance records and associated insurance charges.

Dataset Source:
https://www.kaggle.com/datasets/mirichoi0218/insurance

---

## How to Run

1. Install required libraries

```bash
pip install -r requirements.txt