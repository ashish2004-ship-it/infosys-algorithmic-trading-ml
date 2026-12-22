# Algorithmic Trading & Predictive Analysis of Infosys

## Project Overview
This project focuses on Algorithmic Trading and Predictive Analytics using historical stock market data of Infosys Limited (INFY.NS), listed on the National Stock Exchange of India (NSE). The project uses Python to analyze stock price movements, calculate technical indicators, generate trading signals, and evaluate a Moving Average Crossover trading strategy against a traditional Buy & Hold investment strategy. It demonstrates how quantitative analysis and rule-based trading strategies can support financial decision-making.

## Objectives

- Analyze historical Infosys stock market data.
- Understand stock price movements and trading patterns.
- Calculate technical indicators for predictive analysis.
- Generate automated Buy, Sell, and Hold signals.
- Develop a Moving Average Crossover trading strategy.
- Evaluate trading strategy performance.
- Compare Algorithmic Trading returns with Buy & Hold returns.
- Analyze investment risk using Maximum Drawdown.

## Technologies Used
- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Yahoo Finance
- yfinance

## Dataset

**Company:** Infosys Limited

**Stock Symbol:** INFY.NS

**Exchange:** National Stock Exchange of India (NSE)

**Data Period:** 16 September 2023 to 16 September 2026

**Data Frequency:** Daily Historical Stock Data

### Dataset Features

- Date
- Open
- High
- Low
- Close
- Volume

## Project Modules

### 1. Historical Stock Data Collection
Historical Infosys stock data is collected using the Yahoo Finance API through the Python `yfinance` library.

Activities:
- Download daily stock market data.
- Store historical data in CSV format.
- Load stock data into Pandas DataFrame.
- Examine data structure and missing values.

### 2. Data Cleaning and Visualization
Activities:
- Check missing values.
- Handle missing data using forward fill and backward fill.
- Prepare stock data for analysis.
- Visualize Infosys Closing Price over time.

### 3. Feature Creation and Predictive Analytics
The project calculates the following technical indicators:

| Indicator | Description |
|---|---|
| MA_5 | 5-Day Moving Average |
| MA_20 | 20-Day Moving Average |
| Daily_Return | Daily percentage price change |
| Volatility_20 | 20-Day rolling standard deviation of daily returns |
| Volume_Change | Daily percentage change in trading volume |

These indicators help analyze price trends, market volatility, and trading activity.

### 4. Algorithmic Trading Strategy
The project implements a Moving Average Crossover trading strategy.

**Trading Rules:**

- Buy Signal (1): 5-Day Moving Average crosses above the 20-Day Moving Average.
- Sell Signal (-1): 5-Day Moving Average crosses below the 20-Day Moving Average.
- Hold Signal (0): No crossover signal is generated.

Activities:
- Calculate moving averages.
- Generate Buy, Sell, and Hold signals.
- Display trading signal results.
- Count Buy, Sell, and Hold signals.
- Visualize trading signals alongside stock prices.

### 5. Trading Strategy Evaluation
The project evaluates the trading strategy against a traditional Buy & Hold approach.

Performance Metrics:
- Total Return
- Maximum Drawdown
- Strategy Equity Curve
- Buy & Hold Equity Curve

The analysis helps understand whether the rule-based trading strategy outperforms simply holding the stock over the selected historical period.

## Project Workflow
1. Collect Infosys historical stock data.
2. Load the dataset into Python.
3. Check and handle missing values.
4. Visualize stock closing prices.
5. Calculate technical indicators.
6. Generate Moving Average Crossover signals.
7. Identify Buy, Sell, and Hold opportunities.
8. Calculate trading strategy returns.
9. Compare the strategy with Buy & Hold.
10. Calculate Total Return and Maximum Drawdown.
11. Visualize equity curves.
12. Export the final analysis results.

## Project Files
- `Algorithmic_Trading_&_Predictive_Analysis_of_Infosys.ipynb` – Jupyter Notebook implementation
- `algorithmic_trading_&_predictive_analysis_of_infosys.py` – Python source code
- `INFY_NS_3_year.csv` – Historical Infosys stock dataset

## How to Run the Project

### Using Google Colab
1. Open Google Colab.
2. Upload the Jupyter Notebook.
3. Upload the Infosys stock dataset.
4. Install the required libraries.
5. Update the dataset path if necessary.
6. Run all cells sequentially.

### Using Python

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn yfinance scikit-learn tensorflow
```

Run the Python file:

```bash
python algorithmic_trading_&_predictive_analysis_of_infosys.py
```

Make sure the CSV dataset is available at the file path specified in the script.

## Output Files
The project generates:
- `INFY_NS_3_year.csv` – Historical stock data
- `INFY_Trading_Signals.csv` – Stock data with trading signals and technical indicators
- `INFY_Strategy_Evaluation.csv` – Strategy evaluation and return analysis

## Key Learning Outcomes
- Understanding Algorithmic Trading concepts.
- Applying Python to financial market analysis.
- Calculating technical indicators.
- Developing rule-based trading strategies.
- Understanding Moving Average Crossover signals.
- Evaluating investment returns and risk.
- Comparing active trading strategies with Buy & Hold investing.
- Understanding the limitations of basic quantitative trading systems.

## Limitations
- Moving Average Crossover signals can be delayed.
- False signals may occur in sideways markets.
- Transaction costs and brokerage charges are not included.
- Market news and external economic factors are not considered.
- Historical strategy performance does not guarantee future returns.

## Author
Ashish Sali
MBA FinTech | Algorithmic Trading | Financial Data Analytics | Python

## Disclaimer
This project is developed for academic and educational purposes. It does not provide financial advice or guarantee future stock market performance. Trading decisions should consider market risk, transaction costs, and other financial factors.
