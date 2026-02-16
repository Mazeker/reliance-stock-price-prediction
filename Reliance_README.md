# Reliance Stock Price Prediction using LSTM

## Overview

This project builds a Long Short-Term Memory (LSTM) deep learning model
to forecast stock prices of Reliance Industries using historical market
data.

The objective is to demonstrate time-series modeling, sequence
preparation, deep learning implementation using TensorFlow, and
deployment through a Streamlit interface.

------------------------------------------------------------------------

## Problem Statement

Stock price prediction is a time-series forecasting problem where
historical price patterns are used to predict future values. Traditional
regression models struggle with sequential dependencies, making LSTM
networks suitable due to their ability to retain long-term temporal
information.

This project applies LSTM to model and predict closing prices of
Reliance stock.

------------------------------------------------------------------------

## Dataset

-   Historical stock price data of Reliance Industries
-   Features used: Date, Open, High, Low, Close, Volume
-   Target variable: Closing Price
-   Data preprocessing includes:
    -   Sorting by date
    -   Scaling using MinMaxScaler
    -   Creating time-step sequences for LSTM input

------------------------------------------------------------------------

## Model Architecture

-   Input Layer (time-step sequences)
-   LSTM Layer(s)
-   Dense Output Layer
-   Optimizer: Adam
-   Loss Function: Mean Squared Error (MSE)

The trained model is saved as:

reliance_lstm_model.h5

------------------------------------------------------------------------

## Project Structure

reliance-stock-price-prediction/ │ ├── Forecasting stock prices
(Reliance).ipynb ├── app.py ├── reliance_lstm_model.h5 ├──
reliance_stock_data.csv ├── requirements.txt └── README.md

------------------------------------------------------------------------

## How to Run Locally

### 1. Clone the Repository

git clone https://github.com/Mazeker/reliance-stock-price-prediction.git
cd reliance-stock-price-prediction

### 2. Create Virtual Environment (Recommended)

python -m venv venv venv`\Scripts`{=tex}`\activate`{=tex}

### 3. Install Dependencies

pip install -r requirements.txt

### 4. Run Streamlit App

streamlit run app.py

------------------------------------------------------------------------

## Key Learnings

-   Time-series data preparation for deep learning
-   Sequence windowing for LSTM
-   Model training and persistence
-   Basic ML app deployment using Streamlit
-   Handling scaling and inverse transformation for predictions

------------------------------------------------------------------------

## Future Improvements

-   Add technical indicators (Moving Average, RSI, MACD)
-   Hyperparameter tuning
-   Compare LSTM with GRU and Prophet
-   Add model performance metrics (RMSE, MAE)
-   Deploy on cloud (Streamlit Cloud or AWS)

------------------------------------------------------------------------

## Disclaimer

This project is for educational purposes only. It is not intended for
financial or investment advice.
