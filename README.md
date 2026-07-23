# 📈 StockVision

A **full-stack stock market simulation and prediction platform** built with **Flask**, **SQLite**, and **Machine Learning**. StockVision enables users to analyze stock trends, predict future prices, manage a virtual investment portfolio, and practice trading in a risk-free environment using virtual capital.

> Gain hands-on experience with stock market analysis, portfolio management, and machine learning-powered forecasting—all in one web application.

---

## 📸 Demo

**Live Demo:** *(Add deployment link here if available)*

### Screenshots

| Home               | Portfolio          |
| ------------------ | ------------------ |
| *(Add Screenshot)* | *(Add Screenshot)* |

| Stock Prediction   | Trading Dashboard  |
| ------------------ | ------------------ |
| *(Add Screenshot)* | *(Add Screenshot)* |

---

# ✨ Features

* 📊 Real-time stock data using Yahoo Finance
* 📈 Machine Learning-based stock price prediction
* 💼 Virtual portfolio management
* 💰 Buy and sell stocks with virtual money
* 🔐 User authentication (Register/Login)
* 📉 Historical stock price visualization
* 📋 Transaction history tracking
* 📱 Responsive and modern user interface

---

# 🛠 Tech Stack

| Category         | Technologies          |
| ---------------- | --------------------- |
| Backend          | Flask                 |
| Database         | SQLite, SQLAlchemy    |
| Authentication   | Flask-Login           |
| Machine Learning | Scikit-learn          |
| Data Analysis    | Pandas, NumPy         |
| Data Source      | Yahoo Finance API     |
| Visualization    | Matplotlib            |
| Frontend         | HTML, CSS, JavaScript |

---

# 🏗 System Architecture

```text
                User
                  │
                  ▼
        HTML • CSS • JavaScript
                  │
                  ▼
             Flask Backend
                  │
      ┌───────────┼───────────┐
      │           │           │
 Authentication  Portfolio  Prediction
      │           │           │
      └───────────┼───────────┘
                  │
          SQLite Database
                  │
                  ▼
        Yahoo Finance API
```

---

# 🚀 Key Functionalities

### 📈 Stock Analysis

* View historical stock prices
* Analyze stock performance
* Interactive price visualization
* Real-time market information

### 🤖 Machine Learning Prediction

* Predict future stock prices
* Visualize predicted trends
* Compare historical and predicted values

### 💼 Portfolio Management

* Virtual balance of ₹1,00,000
* Buy and sell stocks
* Track holdings
* Monitor portfolio performance

### 🔐 Authentication

* User registration
* Secure login
* Personalized portfolio
* Session management

---

# 📂 Project Structure

```text
StockVision/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   ├── index.html
│   └── stock.html
│
├── static/
│
├── database/
│
└── docs/
    └── images/
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/harshit-s11/StockVision.git
cd StockVision
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

Open your browser

```text
http://localhost:5000
```

---

# 📊 Application Workflow

```text
User Login
      │
      ▼
Select Stock
      │
      ▼
Fetch Historical Data
      │
      ▼
Generate ML Prediction
      │
      ▼
Display Charts & Forecast
      │
      ▼
Buy / Sell Stocks
      │
      ▼
Update Portfolio
```

---

# 📦 Dependencies

Major libraries used in this project include:

* Flask
* Flask-Login
* Flask-SQLAlchemy
* Flask-CORS
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Yahoo Finance API

See `requirements.txt` for the complete dependency list.

---

# 🚀 Future Enhancements

* Candlestick charts
* LSTM-based stock prediction
* Portfolio analytics dashboard
* Watchlist functionality
* News sentiment analysis
* Email notifications
* Multi-stock comparison
* Cloud deployment

---

# 📄 License

This project is intended for educational and learning purposes.

---

# 👨‍💻 Author

**Harshit Sharma**

B.Tech Computer Science Engineering

VIT Chennai

GitHub: https://github.com/harshit-s11
