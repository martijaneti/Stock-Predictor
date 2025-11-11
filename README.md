Stock Price Prediction and Analysis using LSTM (PyTorch)

This project implements a Long Short-Term Memory (LSTM) neural network using PyTorch to predict and analyze stock prices based on historical data retrieved from Yahoo Finance.
It provides functionality to train the model, evaluate its accuracy, and forecast future price movements.

Overview

The goal of this project is to demonstrate how deep learning techniques can be applied to financial time-series data for stock price forecasting.
It uses the closing prices of a given ticker (default: BTC) and builds an LSTM-based model to predict future values based on past trends.

Features

Downloads and processes historical stock data using Yahoo Finance

Normalizes the data for stable model training

Builds and trains an LSTM model using PyTorch

Evaluates model performance using RMSE (Root Mean Squared Error)

Predicts a configurable number of future days

Visualizes actual, predicted, and forecasted prices along with prediction error

Technologies Used
Category	Tools / Libraries
Programming Language	Python
Data Handling	NumPy, Pandas
Visualization	Matplotlib
Machine Learning	PyTorch
Data Source	yFinance
Preprocessing	Scikit-learn

Example requirements.txt:

numpy
pandas
matplotlib
torch
scikit-learn
yfinance

By default, the model downloads and analyzes Bitcoin (BTC) data from Yahoo Finance starting in 2010.
You can modify the ticker variable in the script to use any valid stock ticker symbol, for example:

ticker = 'AAPL'
