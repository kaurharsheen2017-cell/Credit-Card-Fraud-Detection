# 💳 Credit Card Fraud Detection

A Machine Learning web application that detects **fraudulent credit card transactions** in real time based on transaction features. Built as part of the **CODSOFT Machine Learning Internship**.

---

## 📌 Project Overview

Credit card fraud causes billions in losses annually. This project trains a classification model on anonymized transaction data to flag suspicious transactions, helping financial systems protect customers automatically.

---

## 🛠️ Tech Stack

| Layer | Tools Used |
|---|---|
| Language | Python 3.11 |
| ML Library | scikit-learn |
| Web Framework | Flask |
| Frontend | HTML, CSS |
| Model Storage | joblib / pickle |
| Training Environment | Google Colab |

---

## 📁 Project Structure

```
credit-card-fraud-detection/
├── app.py                  # Flask web application
├── model/
│   └── model.pkl           # Trained ML model
│   └── scaler.pkl          # Feature scaler
├── templates/
│   └── index.html          # Frontend UI
├── requirements.txt        # Python dependencies
└── README.md
```

---

## ⚙️ How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/kaurharsheen2017-cell/Credit-Card-Fraud-Detection.git
cd credit-card-fraud-detection
```
### 2.⚠️ Large files
```bash
 ⚠️ Large files (dataset CSVs and model.pkl) are not included due to 
 GitHub size limits. Download the dataset from Kaggle:
 https://www.kaggle.com/datasets/kartik2112/fraud-detection
 Then run the notebook to generate fraud_model.pkl
```
### 3. Create a virtual environment (recommended)
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

### 4. Install dependencies
```bash
python -m pip install -r requirements.txt
```

### 5. Run the Flask app
```bash
python app.py
```

### 6. Open in browser
```
http://127.0.0.1:5000
```

---

## 🧠 How It Works

1. User enters transaction details (amount, time, anonymized features)
2. Features are scaled using the pre-trained scaler
3. Model predicts: **Fraudulent** or **Legitimate**
4. Result is displayed instantly on the UI

---

## 📥 Input Features

| Feature | Description |
|---|---|
| Time | Seconds elapsed from first transaction |
| Amount | Transaction amount |
| V1–V28 | PCA-transformed anonymized features |

---

## ⚠️ Handling Class Imbalance

Fraud datasets are highly imbalanced (very few fraud cases vs legitimate). This project addresses it using:
- **SMOTE** (Synthetic Minority Oversampling) or
- **Class weight balancing** in the classifier

---

## 📦 Requirements

```
flask
scikit-learn==1.3.0
joblib
numpy
pandas
imbalanced-learn
```

---

## 📊 Model Details

- **Algorithm:** Random Forest / Logistic Regression
- **Training Data:** Credit Card Fraud Detection Dataset (Kaggle)
- **Target Variable:** `Class` (1 = Fraud, 0 = Legitimate)
- **Key Challenge:** Severe class imbalance (~0.17% fraud cases)

---

## 🎓 Internship Details

- **Internship:** CODSOFT Machine Learning Internship
- **Task:** Credit Card Fraud Detection
- **Intern:** Harsheen Kaur

---

## 📬 Connect

[![GitHub](https://img.shields.io/badge/GitHub-kaurharsheen2017--cell-black?logo=github)](https://github.com/kaurharsheen2017-cell)
