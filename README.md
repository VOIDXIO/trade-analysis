# 📈 Bitcoin Market Sentiment vs Trader Performance Analysis

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **Hyperliquid trader performance**. By combining historical trading data with market sentiment, the project uncovers behavioral patterns, evaluates trader profitability under different market conditions, and derives insights that can support smarter trading strategies.

---

## 📌 Project Objective

The primary objective of this project is to:

- Analyze how market sentiment influences trader performance.
- Identify profitable trading behaviors across different market conditions.
- Discover hidden patterns in trading activity.
- Generate actionable insights that can improve trading strategies.

---

## 📂 Dataset

### 1. Historical Trader Data
Contains Hyperliquid trading records with features such as:

- Account
- Coin
- Execution Price
- Size (USD & Tokens)
- Side (BUY/SELL)
- Closed PnL
- Fee
- Timestamp

### 2. Bitcoin Fear & Greed Index

Contains daily Bitcoin market sentiment including:

- Date
- Sentiment Classification
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## 📊 Analysis Performed

- Data Cleaning & Inspection
- Dataset Merging
- Missing Value Analysis
- Trader Performance by Market Sentiment
- Win Rate Analysis
- Buy vs Sell Analysis
- Trade Size Analysis
- Coin-wise Profitability Analysis
- Top Trader Performance
- Top Trader Behavior Across Market Sentiment
- Correlation Analysis
- Statistical Significance Testing (ANOVA)
- Trading Hour Analysis
- Trading Strategy Evaluation
- Trader Efficiency Analysis

---

## 📈 Key Findings

- Trader profitability differs significantly across market sentiment categories.
- Extreme Greed recorded the highest average profit per trade.
- Fear generated the highest cumulative trading profit.
- SELL trades outperformed BUY trades during Greed and Extreme Greed markets.
- BUY trades produced higher average returns during Fear markets.
- Larger USD trade sizes showed a weak positive relationship with profitability.
- Trading performance varied by hour of the day, suggesting timing influences returns.
- Top traders followed different strategies, with some performing better during Fear while others excelled during Extreme Greed.

---

## 📊 Statistical Validation

An ANOVA test was performed to determine whether trader profitability differs across sentiment categories.

- **F-statistic:** 9.06
- **P-value:** 2.57 × 10⁻⁷

The results indicate that trader profitability varies significantly with market sentiment.

---

## 📁 Repository Structure

```
.
├── Bitcoin_Sentiment_Analysis.ipynb
├── historical_data.csv
├── fear_greed_index.csv
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/bitcoin-market-sentiment-analysis.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

Run all cells to reproduce the analysis.

---

## 📌 Future Improvements

- Build a predictive machine learning model for trader profitability.
- Create an interactive Streamlit dashboard.
- Add risk-adjusted performance metrics.
- Perform portfolio-level analysis.
- Include additional market indicators such as volatility and trading volume.

---

## 👨‍💻 Author

**Dipak Choudhary**

B.Tech Computer Science & Engineering

---

## ⭐ If you found this project useful, consider giving it a star!
