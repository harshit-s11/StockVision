<p align="center">
  <img src="banner.png" alt="StockVision Banner" width="100%">
</p>

# 📈 StockVision

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Yahoo Finance](https://img.shields.io/badge/Yahoo-Finance-6001D2?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

A full-stack stock market simulation and prediction platform built with **Flask**, **SQLite**, and **Machine Learning**.

StockVision enables users to analyze historical stock trends, generate machine learning-based price predictions, manage a virtual investment portfolio, and practice stock trading in a risk-free environment using virtual capital.

---

# 📖 Project Overview

StockVision is designed to provide a realistic stock market simulation platform that combines financial data analysis with machine learning-powered forecasting.

The application integrates real-time market data from Yahoo Finance, allowing users to monitor stock performance, predict future prices, manage virtual investments, and gain hands-on experience with stock trading without financial risk.

---

# ✨ Features

- Real-time stock market data using Yahoo Finance
- Machine Learning-based stock price prediction
- Historical stock trend visualization
- Virtual portfolio management
- Buy and sell stocks using virtual capital
- User authentication and account management
- Transaction history tracking
- Responsive web interface

---

# 🛠 Tech Stack

| Category | Technologies |
|----------|--------------|
| Backend | Flask |
| Database | SQLite, SQLAlchemy |
| Authentication | Flask-Login |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Market Data | Yahoo Finance API |
| Visualization | Matplotlib |
| Frontend | HTML, CSS, JavaScript |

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
      ┌───────────┼────────────┐
      │           │            │
 Authentication Portfolio Prediction
      │           │            │
      └───────────┼────────────┘
                  │
          SQLite Database
                  │
                  ▼
        Yahoo Finance API
```

---

# 🚀 Core Modules

## 📈 Stock Analysis

- Historical stock price visualization
- Market trend analysis
- Real-time stock information
- Performance monitoring

### 🤖 Machine Learning Prediction

- Stock price forecasting
- Historical vs predicted comparison
- Trend visualization

### 💼 Portfolio Management

- Virtual investment balance
- Buy and sell stocks
- Holdings management
- Portfolio performance tracking

### 🔐 Authentication

- User Registration
- Secure Login
- Personalized Portfolio
- Session Management

---

# 🔄 Application Workflow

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

# 📂 Project Structure

```text
StockVision/
│
├── app.py
├── banner.png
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

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/harshit-s11/StockVision.git
```

---

## Navigate to the Project

```bash
cd StockVision
```

---

## Create a Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://localhost:5000
```

---

# 📊 Machine Learning Pipeline

```text
Historical Stock Data
          │
          ▼
Data Preprocessing
          │
          ▼
Feature Engineering
          │
          ▼
Machine Learning Model
          │
          ▼
Price Prediction
          │
          ▼
Forecast Visualization
```

---

# 💼 Applications

- Stock Market Education
- Portfolio Simulation
- Financial Data Analysis
- Investment Strategy Practice
- Machine Learning Demonstration
- FinTech Learning Platform

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience with:

- Full-Stack Web Development
- Flask Application Development
- RESTful Backend Architecture
- Database Design with SQLite
- SQLAlchemy ORM
- User Authentication
- Machine Learning Integration
- Financial Data Analysis
- Data Visualization

---

# 🔮 Future Enhancements

- LSTM-based Deep Learning Prediction
- Candlestick Charts
- Portfolio Analytics Dashboard
- Watchlist Functionality
- News Sentiment Analysis
- Email Notifications
- Multi-stock Comparison
- Docker Support
- Cloud Deployment
- REST API

---

# 📜 License

This project is intended for educational and learning purposes.

---

# 👨‍💻 Author

**Harshit Sharma**

Final-year B.Tech Computer Science Engineering Student

VIT Chennai

🔗 GitHub: https://github.com/harshit-s11

🔗 LinkedIn: https://linkedin.com/in/harshit-sharma24

---

⭐ If you found this repository useful, consider giving it a star.
