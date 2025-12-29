# Housing-Price-Prediction-Web-App

# Project Overview
This is an end-to-end Machine Learning based Housing Price Prediction Web Application.
The app predicts house prices using multiple regression models and displays model evaluation results through a simple and clean web interface built with Flask.

# Features

User-friendly web interface

Real-time house price prediction

Multiple regression models selection

Model evaluation results (MAE, MSE, R²)

Pre-trained models loaded using pickle files

# Machine Learning Models Used

Linear Regression (Best performing)

Ridge Regression

Lasso Regression

ElasticNet

Polynomial Regression

Random Forest

XGBoost

LightGBM

KNN

SVM

ANN

SGD Regressor

# Best Model Performance

Linear / Ridge / Lasso Regression

R² Score approximately 0.91

Low MAE and MSE compared to other models

# Input Features

Average Area Income

Average Area House Age

Average Area Number of Rooms

Average Area Number of Bedrooms

Area Population

# Project Structure

app.py

model.py

trained model files (.pkl)

templates folder

model_evaluation_results.csv

screenshots folder

# How to Run the Project

Install required libraries

Run the application using:
python app.py

Open browser and go to:
http://127.0.0.1:5000/
