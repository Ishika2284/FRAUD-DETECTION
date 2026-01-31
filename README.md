# SentinAI: Real-Time Fraud Detection System 🛡️💸

## 📌 Project Overview
SentinAI is a data analytics and machine learning project designed to identify fraudulent financial transactions. In an era where digital payments are the norm, identifying unauthorized transactions in milliseconds is critical. This project uses a **Random Forest Classifier** to predict the likelihood of fraud based on user behavior, location, and transaction metadata.

## 📊 The Dataset
The project uses a synthetic dataset of 50,000 transactions featuring:
- **Transaction Metadata:** Amount, Type (POS, Online, ATM), and Timestamp.
- **User Behavior:** Daily transaction count, 7-day average spend, and failed transaction attempts.
- **Geospatial Data:** Transaction distance from the user's home and IP address flags.
- **Target:** `Fraud_Label` (0 = Legitimate, 1 = Fraudulent).

## 🚀 Key Features & Workflow

### 1. Exploratory Data Analysis (EDA)
Used **Seaborn** and **Matplotlib** to identify key risk indicators. 
- Discovered a high correlation between `Failed_Transaction_Count_7d` and fraud.
- Visualized spending patterns showing that fraud often occurs at unusual hours.



### 2. Feature Engineering
- Extracted temporal features (`Hour`, `DayOfWeek`) from timestamps.
- Encoded categorical variables (Merchant Category, Card Type) using `LabelEncoder`.
- Handled data leakage by identifying and isolating "overly predictive" features like `Risk_Score`.

### 3. Machine Learning Pipeline
- **Scaling:** Applied `StandardScaler` to normalize feature ranges.
- **Model:** Implemented a **Random Forest Classifier** (100 Decision Trees).
- **Validation:** Utilized `Stratified Train-Test Split` to maintain fraud percentage across sets.



## 📈 Performance Results
- **Accuracy:** 90%+ (Realistic Model)
- **Precision:** High precision to minimize "False Positives" (annoying real customers).
- **Recall:** Focused on catching as many "False Negatives" (missed thieves) as possible.

## 🛠️ Tech Stack
- **Language:** Python 3.10+
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook / VS Code

