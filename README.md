# Ethereum On-Chain Fraud Detection

This project focuses on identifying fraudulent behavior patterns within Ethereum blockchain transactions. Using statistical analysis and feature engineering, I developed a framework to differentiate between standard, active user wallets and malicious actors (often linked to Sybil attacks or rapid asset laundering).

## Project Overview

The core objective was to build a robust pipeline capable of processing raw transaction data, handling missing values through statistical imputation, and extracting meaningful behavioral insights. I moved beyond simple data cleaning by implementing variance-based feature selection and targeted imputation to ensure the integrity of the predictive model.

## Key Technical Decisions

* **Data Cleansing & Variance Filtering:** I programmatically identified and removed constant columns that lacked predictive power, which prevented common numerical errors (like `NaN` values) during correlation analysis.
* **Intelligent Imputation:** Instead of applying generic zero-filling, I used median-based imputation for temporal data to preserve the actual speed of transactions, while using zero-anchoring only for volume-based metrics.
* **Behavioral Analysis:** The analysis revealed that fraudulent accounts (Flagged 1) exhibit a drastically different interaction radius compared to normal users, with significantly lower transaction counts and a tendency to interact with a very limited number of counterparties.

## Pipeline Workflow

1. **Ingestion & Preprocessing:** Load raw transaction datasets and filter out non-essential metadata.
2. **Feature Engineering:** Apply variance checks and data-type-aware imputation.
3. **Statistical Modeling:** Calculate correlation matrices to identify the primary features linked to fraudulent activity.
4. **Behavioral Profiling:** Group data by `FLAG` to compare mean interaction behaviors between malicious and legitimate addresses.

## Tech Stack

* **Language:** Python
* **Data Processing:** Pandas, NumPy
* **Analysis:** Scikit-Learn (for correlation and statistical modeling)

## Results

The final analysis successfully highlighted that metrics such as "Time Difference between first and last transaction" have a strong negative correlation with fraud, indicating that malicious actors typically use "disposable" wallets for short-term operations.

---

*This project was developed as part of my ongoing work in blockchain analytics and data science.*