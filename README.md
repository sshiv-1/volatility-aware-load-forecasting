# Here is a clean, research-style README.md tailored exactly to your experiment, architecture, and conclusions.

# You can paste this directly into README.md.

# 

# Volatility-Aware Load Forecasting with Conv1D-LSTM Hybrid

# 

# This project explores short-term electricity demand forecasting using a hybrid Conv1D + LSTM architecture, augmented with volatility-aware features and benchmarked against classical ARIMA/SARIMA hybrids.

# 

# The goal was to evaluate whether:

# 

# volatility-aware switching improves forecasts

# ARIMA/LSTM hybrid improves performance

# residual modeling improves accuracy

# Dataset

# 

# Household power consumption dataset (multivariate time series)

# 

# Features used:

# 

# Global\_active\_power

# Global\_reactive\_power

# Voltage

# Global\_intensity

# Sub\_metering\_1

# Sub\_metering\_2

# Sub\_metering\_3

# rolling volatility features

# moving averages

# ramp feature

# load factor

# 

# Engineered features:

# 

# vol\_6h  = rolling std (6)

# vol\_24h = rolling std (24)

# ma\_6h   = rolling mean (6)

# ma\_24h  = rolling mean (24)

# ramp    = first difference

# load\_factor = ma\_24h / power

# 

# Total features: 13

# 

# Train / Validation / Test Split

# Train : 24,212 (70%)

# Val   : 6,918  (20%)

# Test  : 3,459  (10%)

# Model Architecture — Conv1D + LSTM Hybrid

# 

# Architecture inspired by:

# https://www.kaggle.com/code/akbarprdna/conv1d-lstm-power-forecasting-mae-0-0299

# 

# Model:

# 

# Conv1D feature extractor

# stacked LSTM temporal encoder

# feedforward forecasting head

# 

# Parameter count:

# 

# Trainable params: 147K

# 

# Architecture:

# 

# Input → Conv1D → LSTM → LSTM → Dense → Forecast

# 

# Detailed model:

# 

# Conv1D(n\_features → 64)

# ReLU

# Conv1D(64 → 32)

# ReLU

# MaxPool1D

# 

# LSTM(32 → 128)

# LSTM(128 → 64)

# 

# Linear(64 → 64)

# Dropout(0.2)

# Linear(64 → 24)

# 

# Prediction horizon:

# 

# n\_future = 24

# Training

# 

# Early stopping:

# 

# Stopped at epoch 13

# 

# GPU used:

# 

# CUDA enabled

# 

# Loss:

# 

# MSE Loss

# Baseline Performance (LSTM)

# 

# Validation RMSE:

# 

# 0.7226 kW

# 

# Test RMSE:

# 

# 1.1772 kW

# Volatility Switching Experiment

# 

# A volatility threshold-based hybrid switch was tested:

# 

# Vol threshold: 0.7721

# 

# Hybrid switching:

# 

# low volatility  → ARIMA

# high volatility → LSTM

# 

# Results:

# 

# k = 0.5  | Val RMSE: 0.8076 | Test RMSE: 1.1964

# k = 1.0  | Val RMSE: 0.8060 | Test RMSE: 1.1995

# k = 2.0  | Val RMSE: 0.8052 | Test RMSE: 1.2065

# k = 5.0  | Val RMSE: 0.8119 | Test RMSE: 1.2244

# k = 10.0 | Val RMSE: 0.8271 | Test RMSE: 1.2395

# k = 20.0 | Val RMSE: 0.8448 | Test RMSE: 1.2505

# Key Finding

# 

# Hybrid ARIMA-LSTM switching did not outperform standalone LSTM.

# 

# Observations:

# 

# LSTM captured both linear and nonlinear patterns

# volatility-based switching degraded performance

# ARIMA did not provide complementary benefit

# hybrid increased complexity without improving accuracy

# 

# Conclusion:

# 

# Standalone Conv1D-LSTM remains superior for this dataset

# SARIMA Analysis

# 

# SARIMAX model:

# 

# SARIMAX(2,0,0)x(1,0,0,24)

# 

# Seasonality:

# 

# m = 24 (daily cycle)

# 

# However, SARIMA hybrid integration did not improve results.

# 

# Final Conclusion

# Conv1D + LSTM effectively captures:

# trend

# seasonality

# volatility

# nonlinear demand patterns

# ARIMA/SARIMA hybridization provides no measurable improvement

# Volatility-aware switching is not beneficial for this dataset

# Repository Structure

# notebooks/

# plots/

# logs/

# models/

# README.md

# Results Summary

# Model	Test RMSE

# Conv1D-LSTM	1.1772

# Volatility Hybrid	1.1964 — 1.2505

# SARIMA Hybrid	no improvement

# 

# Best Model:

# 

# Conv1D + LSTM

