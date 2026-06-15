# Ethereum On-Chain Fraud Detection

This project focuses on identifying fraudulent behavior patterns within Ethereum blockchain transactions using statistical analysis and advanced feature engineering. The framework effectively differentiates between standard, active user wallets and malicious actors (often linked to Sybil attacks or rapid asset laundering).

## Project Overview

The core objective was to build a robust data pipeline capable of processing highly dimensional raw transaction data (~10k records), handling missing values through data-type-aware statistical imputation, and extracting behavioral insights. This framework moves beyond simple data cleaning by implementing variance-based feature selection to safeguard the integrity of downstream predictive models.

## Key Technical Decisions

* **Data Cleansing & Variance Filtering:** Programmatically identified and eliminated constant variance columns (`std() == 0`). This pre-processing layer prevents mathematical indeterminacy and eliminates numerical errors (such as `NaN` values) during dense correlation mapping.
* **Intelligent Statistical Imputation:** Avoided generic zero-filling by applying targeted imputation strategies. Used median-based imputation for highly sensitive temporal fields to preserve transaction velocity metrics, while anchoring volume-based metrics at zero.
* **Behavioral Profiling:** Grouped data by the target variable (`FLAG`) to isolate anomalies. The analysis proved that malicious actors operate via "disposable accounts"—characterized by short-term usage and a 96% reduction in transaction frequency compared to legitimate users.

## Pipeline Workflow

1. **Ingestion & Metadata Filtering:** Ingesting raw blockchain ledgers and programmatically dropping internal index artifacts and uninformative text metadata.
2. **Feature Engineering & Imputation:** Applying statistical variance checks and executing data-type-aware missing value treatments.
3. **Statistical Modeling:** Calculating linear correlation matrices wrapped with `.dropna()` handling to map features directly linked to anomalous activity.
4. **Behavioral Benchmarking:** Aggregating data distributions to contrast interaction radii between fraud-flagged addresses and regular counterparties.

## Tech Stack

* **Language:** Python
* **Data Processing & Analytics:** Pandas, NumPy
* **Methodologies:** Exploratory Data Analysis (EDA), Statistical Imputation, Correlation Analysis
* **Version Control:** Git

## Key Insights & Results

The mathematical matrix successfully highlighted that the feature **"Time Difference between first and last transaction"** has a powerful negative correlation with fraudulent behavior. This confirms the operational thesis: malicious nodes typically spin up ephemeral wallets for short-term operations, maintaining a significantly tighter network radius (interacting with an average of 12 unique addresses versus the 35 found in legitimate user profiles).

---
*Developed as part of an advanced portfolio in blockchain analytics and data engineering.*