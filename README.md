# 🤖 FUTURE_ML_02 - AI-Powered Customer Support Ticket Classification System

## 📌 Overview

This project is an AI-powered Customer Support Ticket Classification System developed using Natural Language Processing (NLP) and Machine Learning.

The system automatically analyzes customer support tickets, classifies them into categories, predicts priority levels, performs sentiment analysis, and generates automated responses through an interactive Streamlit dashboard.

---

## 🚀 Features

* Support Ticket Category Classification
* Priority Prediction
* Sentiment Analysis
* Automated Response Generation
* Interactive Streamlit Dashboard
* Dataset Analytics Visualization

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* NLTK
* TF-IDF Vectorization
* Logistic Regression
* TextBlob
* Streamlit

---

## 📂 Project Structure

```text
FUTURE_ML_02_Support_Ticket_Classification/
│
├── app.py
├── train_model.py
├── support_tickets.csv
├── requirements.txt
├── README.md
│
├── models/
│   ├── category_model.pkl
│   ├── priority_model.pkl
│   └── vectorizer.pkl
│
└── screenshots/
    ├── home.png
    ├── prediction.png
    └── analytics.png
```

---

## 📊 Machine Learning Workflow

1. Data Collection
2. Text Preprocessing
3. TF-IDF Feature Extraction
4. Category Classification
5. Priority Prediction
6. Sentiment Analysis
7. Automated Response Generation
8. Dashboard Visualization

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/FUTURE_ML_02_Support_Ticket_Classification.git
```

Move into the project folder:

```bash
cd FUTURE_ML_02_Support_Ticket_Classification
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Train the model:

```bash
python train_model.py
```

Run the Streamlit application:

```bash
python -m streamlit run app.py
```

---

## 🧪 Sample Test Case

**Input:**

```text
My payment failed and money was deducted from my account.
```

**Output:**

```text
Category: Billing
Priority: High
Sentiment: Negative
```

---

## 📈 Future Improvements

* BERT-Based Classification
* Multi-language Support
* Cloud Deployment
* Real-Time Ticket Assignment
* Advanced Analytics Dashboard

---

## 👨‍💻 Author

**Sai Teja**

FUTURE_ML_02 Internship Project
