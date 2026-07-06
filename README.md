# Optiver Realized Volatility Prediction Pipeline

## 📌 Project Overview
This repository contains a production-ready financial data science pipeline built to solve the **Optiver Realized Volatility Prediction** challenge. The objective is to accurately forecast short-term asset volatility over 10-minute windows using highly granular, hundreds of millions of rows of financial market data (book and trade data). 

Accurate volatility forecasting is a critical requirement in quantitative trading and banking risk management, directly impacting option pricing structures and capital protection.

## 🚀 Architectural Methodology
Instead of relying on heavy black-box architectures, this pipeline focuses on extreme feature engineering and optimization, combining speed with high statistical rigor:
- **Feature Engineering:** Extracted micro-structural market indicators including Weighted Average Price (WAP), Log Returns, Bid-Ask Spreads, and realized volatility over multiple rolling sub-windows.
- **Model Architecture:** Implemented a highly optimized **K-Nearest Neighbors (KNN)** framework augmented with **Adaptive Weighting Mechanisms** to map non-linear spatial dependencies in multi-dimensional market regimes.
- **Evaluation Metric:** Optimized entirely around the competition's strict **Root Mean Square Percentage Error (RMSPE)** metric to ensure minimal prediction bias during high-turbulence market periods.

## 🛠️ Tech Stack & Dependencies
- **Core Language:** Python
- **Data Infrastructure:** NumPy, SciPy, Pandas
- **Machine Learning Framework:** Scikit-Learn
- **Visualization:** Matplotlib, Seaborn

## 📂 Repository Structure
- `optiver-realized-volatility-prediction.ipynb` -> Core production-ready notebook containing data processing, feature extraction, training loops, and inference logic.
- `README.md` -> High-level business and technical documentation.

https://www.kaggle.com/code/ashrafsalahedlin/optiver-realized-volatility-prediction
