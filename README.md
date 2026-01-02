# Car Price Prediction

## Overview

This project involves predicting car prices using supervised machine learning regression models. Multiple regression algorithms were implemented and evaluated to identify the best-performing model.

## Dataset

* Name: Car Price Prediction Dataset
* Source: Kaggle
* Link: https://www.kaggle.com/datasets/hellbuoy/car-price-prediction

The dataset includes various car attributes used to estimate vehicle prices.

## Approach

### Data Loading \& Exploration

* Loaded the dataset using Pandas
* Checked for missing values and duplicates
* Performed basic statistical analysis
* Visualized relationships between features using correlation plots and pairplots

### Preprocessing

* Encoded categorical features using Label Encoding and One-Hot Encoding
* Normalized numerical features
* Split the dataset into training (80%) and testing (20%) sets

### Model Training

The following regression models were trained using the same dataset split:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* XGBoost Regressor
* Neural Network Regressor

### Evaluation Metric

* Primary metric: R² Score
* RMSE and MAE were calculated internally

## Results

* Best Performing Model: Random Forest Regressor
* R² Score: 0.956

## How to Run

1. Clone the repository
2. Open the notebook containing the car price prediction project
3. Run all cells in order to:

   * Load and preprocess the data
   * Train regression models
   * Evaluate and compare results

## Summary

The Random Forest Regressor delivered the highest R² score, demonstrating strong performance due to its ability to handle feature interactions and noise in the car price dataset.

