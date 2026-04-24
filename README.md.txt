# 🤖 AI-Based Financial Trading Simulator (FinTrader)

## 📌 Project Overview
FinTrader is an AI-powered stock trading simulator that allows users to practice trading using virtual money (paper trading). The system uses a Deep Q Network (DQN) model to suggest Buy, Sell, or Hold actions based on stock market data.

This project helps users understand stock trading concepts and demonstrates how Artificial Intelligence can be applied in financial decision-making.

---

## 🎯 Features

- 📊 Real-time stock data using Yahoo Finance API  
- 🤖 AI-based trading decisions (Buy / Sell / Hold)  
- 💰 Paper trading with virtual money (no real risk)  
- 📦 Multi-stock portfolio management  
- 📈 Graph visualization of stock prices  
- 📋 Trade history tracking  
- 👤 User login and signup system  
- 📊 AI vs User performance comparison  

---

## 🛠️ Technology Stack

- **Frontend:** Streamlit  
- **Backend:** Python  
- **AI Model:** PyTorch (Deep Q Network - DQN)  
- **Database:** SQLite (`users.db`)  
- **API:** Yahoo Finance (`yfinance`)  
- **Visualization:** Matplotlib  

---

## 🧠 AI Model Details

- Model Used: Deep Q Network (DQN)  
- Input Features:
  - Stock price  
  - User balance  
  - Number of shares  
  - Net worth  
- Output:
  - BUY  
  - SELL  
  - HOLD  

---

## 📂 Project Structure
trading_rl_ai/
│
├── app.py # Main application file
├── trading_model.pth # Trained AI model
├── users.db # Database file
│
├── database/
│ └── schema.sql # Database schema
│
└── README.md # Project documentation

---

## ⚙️ Installation & Setup

### Step 1: Install Required Libraries
pip install streamlit yfinance pandas torch matplotlib


### Step 2: Run the Application

streamlit run app.py


---

## ▶️ Application Running

- After running the above command, the app will open in your browser  
- If not, open manually:  http://localhost:8501
- Login or Signup to start using the system  

---

## 📊 How the System Works

1. User logs in or signs up  
2. Selects a stock (Ujjivan, Equitas, GMR, etc.)  
3. AI suggests an action (Buy/Sell/Hold)  
4. User performs trading using virtual money  
5. Portfolio and trade history are updated  
6. AI vs User performance is displayed  

---

## 📈 Graph Explanation

- **X-axis:** Time steps (trading days)  
- **Y-axis:** Stock closing price  

---

## 🎯 Objectives

- Develop a paper trading system  
- Implement AI-based trading using DQN  
- Provide real-time stock data  
- Compare AI and user performance  
- Create an interactive user interface  

---

## ⚠️ Disclaimer

This project is for educational purposes only.  
No real money is used, and predictions should not be used for actual trading.

---

## 🚀 Future Enhancements

- Add more stocks  
- Improve AI model performance  
- Deploy on cloud  
- Add advanced trading strategies  
- Enhance UI design  

---

## 👩‍💻 Contributors

- AVL. Amrutha 
- M. Sanju Sree
- M. Vinuthan  

---

## 📚 References

- Sutton & Barto - Reinforcement Learning  
- Deep Reinforcement Learning for Trading (arXiv)  
- PyTorch Documentation  
- Yahoo Finance API  
- Streamlit Documentation  

---

## 📜 License

This project is developed for academic purposes.