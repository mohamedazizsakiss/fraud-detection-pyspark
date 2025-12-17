# 🛡️ Real-Time Credit Card Fraud Detection with PySpark

## 📌 Project Overview
A Machine Learning pipeline built with **PySpark** to detect fraudulent credit card transactions. The project handles a dataset of **1 million transactions** with severe class imbalance (8.7% fraud).

## 🚀 Key Features
* **Data Processing:** Vector Assembly, Scaling, and handling Class Imbalance (~1:11 ratio).
* **Modeling:** Comparison between **Random Forest** and **Weighted Gradient Boosted Trees (GBT)**.
* **Results:** The final Weighted GBT model achieved **98.8% Recall** and **92.3% Precision**.
* **Deployment:** Model serialization for real-time inference.

## 🛠️ Technologies
* **Apache Spark (PySpark)**
* **Python** (Google Colab)
* **MLlib** (Machine Learning Library)

## 📊 Results
| Model | Recall (Fraud Catch Rate) | Precision |
| :--- | :--- | :--- |
| Random Forest | 97.6% | 82.0% |
| **Weighted GBT** | **98.8%** | **92.3%** |

## 📂 Dataset
Used the [Credit Card Fraud Dataset](https://www.kaggle.com/datasets/dhanushnarayananr/credit-card-fraud) from Kaggle.
