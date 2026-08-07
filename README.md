# 📊 Portfolio Optimization using Modern Portfolio Theory & Monte Carlo Simulation

A quantitative finance project that applies **Modern Portfolio Theory (MPT)** and **Monte Carlo Simulation** to construct an optimal stock portfolio by maximizing risk-adjusted returns.

This project demonstrates the complete workflow of portfolio analysis—from data preprocessing and visualization to portfolio simulation and optimization using Python.

---

## 📌 Project Overview

Portfolio optimization is one of the fundamental problems in quantitative finance.

The objective of this project is to determine the **optimal allocation of capital across multiple assets** by analyzing historical stock performance, estimating expected returns and risk, and evaluating thousands of randomly generated portfolios.

Using **Monte Carlo Simulation**, the project identifies portfolios that provide the best trade-off between return and volatility while maximizing the **Sharpe Ratio**.

---

## 🎯 Objectives

- Analyze historical stock price data
- Compute daily and cumulative returns
- Visualize stock performance
- Generate random portfolio allocations
- Simulate thousands of portfolios
- Calculate expected portfolio return and volatility
- Identify the Maximum Sharpe Ratio Portfolio
- Construct the Efficient Frontier

---

## 📂 Dataset

The project uses historical stock market data containing:

- Daily Open
- High
- Low
- Close
- Adjusted Close
- Trading Volume

The notebook imports stock price data and performs preprocessing before portfolio analysis.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- yFinance
- Jupyter Notebook

---

## 📈 Workflow

### 1. Data Collection

- Load historical stock price data
- Inspect missing values
- Data cleaning and preprocessing

---

### 2. Return Calculation

Compute:

- Daily Returns
- Percentage Returns
- Cumulative Returns

These metrics provide the foundation for portfolio performance analysis.

---

### 3. Exploratory Data Analysis

Visualizations include:

- Individual stock price trends
- Daily return distributions
- Comparative stock performance
- Interactive financial charts

---

### 4. Portfolio Construction

Random portfolio weights are generated while ensuring:

- All weights are positive
- Total portfolio weight equals 100%

This creates realistic investment portfolios.

---

### 5. Monte Carlo Simulation

Thousands of random portfolios are generated.

For each portfolio, the following metrics are calculated:

- Expected Annual Return
- Annual Volatility
- Sharpe Ratio
- Portfolio Allocation

The simulation helps explore the entire risk-return space.

---

### 6. Portfolio Optimization

The project identifies:

- ✅ Maximum Sharpe Ratio Portfolio
- ✅ Minimum Risk Portfolio
- ✅ Efficient Portfolio Allocation

These portfolios represent optimal investment decisions under Modern Portfolio Theory.

---

## 📊 Financial Concepts Covered

- Modern Portfolio Theory (MPT)
- Risk–Return Trade-off
- Portfolio Diversification
- Expected Return
- Portfolio Volatility
- Covariance Matrix
- Correlation Analysis
- Sharpe Ratio
- Efficient Frontier
- Monte Carlo Simulation

---

## 🚀 Project Structure

```
Portfolio-Optimization/
│
├── Final Capstone Project.ipynb
├── Amazon.csv
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/portfolio-optimization.git
```

Install dependencies

```bash
pip install pandas numpy matplotlib plotly yfinance
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Final Capstone Project.ipynb
```

Run all cells sequentially.

---

## 📈 Key Outputs

- Historical Stock Analysis
- Daily Return Calculation
- Portfolio Return & Risk Estimation
- Monte Carlo Portfolio Simulation
- Maximum Sharpe Ratio Portfolio
- Optimal Asset Allocation
- Interactive Financial Visualizations

---

## 💼 Skills Demonstrated

- Quantitative Finance
- Portfolio Optimization
- Modern Portfolio Theory
- Monte Carlo Simulation
- Financial Data Analysis
- Time Series Analysis
- Risk Analytics
- Data Visualization
- Python Programming
- Statistical Analysis

---

## 🔮 Future Enhancements

- Black-Litterman Portfolio Optimization
- Mean-Variance Optimization using SciPy
- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Portfolio Rebalancing Strategy
- Factor-Based Portfolio Construction
- ESG Portfolio Optimization
- Machine Learning-Based Return Forecasting

---

## 📚 Learning Outcomes

This project demonstrates how quantitative techniques can be used to build data-driven investment portfolios by balancing risk and return. It combines financial theory with practical implementation using Python, making it an excellent foundation for quantitative research, portfolio management, and investment analytics.

---

## 👩‍💻 Author

**Harshita Chopra**

B.Tech, IIT (BHU) Varanasi

**Areas of Interest**

- Quantitative Research
- Portfolio Optimization
- Asset Management
- Machine Learning in Finance
- Risk Analytics
- Financial Data Science
