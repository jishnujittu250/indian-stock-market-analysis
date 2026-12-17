# Indian Stock Market Performance & Risk Analysis (2024-2026)

An end-to-end exploratory data analysis (EDA) of 50 NIFTY 50 stocks using Python.

**Author:** Jishnu VV
**Course:** AI-Driven Data Analytics - Final Project

## Problem Statement
Which NIFTY 50 stocks rewarded investors best, and how much risk did they carry? The project compares returns, volatility, trading volume and co-movement across 50 stocks and their industries.

## Dataset
- **Source:** DhanHQ Historical Data API, NSE India and Dhan Instrument Master
- **Size:** 35,850 rows x 18 columns (50 stocks x 717 trading days, Jan 2024 - Nov 2026)
- **Columns:** Date, Symbol, Company_Name, Industry, ISIN, Open, High, Low, Close, Volume, Previous_Close, Price_Change, Change_Percentage, and others

## What the Notebook Covers
1. **Data loading and overview:** shape, data types, summary statistics
2. **Pre-processing:** data types, missing values, duplicates, logic checks, outliers
3. **Feature engineering:** 25 new features (returns, gap, intraday range, moving averages, RSI, rolling volatility, volume ratio, drawdown, market return)
4. **Stock-level summary:** total return, CAGR, volatility, Sharpe ratio, maximum drawdown, beta
5. **Univariate analysis:** distributions of returns, prices and volume
6. **Bivariate analysis:** price trends, industry returns, volume vs price moves, calendar effects, signal tests
7. **Multivariate analysis:** correlations, risk-return bubble chart, treemap, heatmaps
8. **Insights, conclusion and recommendations**

About 25 visualisations are included, 10 of them interactive (Plotly).

## Data Cleaning Decisions
- **Missing values:** 50 values (the first trading day of each stock) were filled using that day's Open price and flagged with `Is_First_Record`.
- **Outliers:** detected per stock with the IQR rule (1,577 daily returns, 4.4%). They were kept, because they are real market moves, and flagged with `Is_Return_Outlier`.
- **Duplicates and logic checks:** none found.

## Key Insights
1. 38 of 50 stocks gained (median +27%), but performance was very uneven: BSE +413% versus TMPV -45%.
2. Higher-beta stocks earned more, but the best risk-adjusted returns came from BSE, ETERNAL and BHARTIARTL.
3. IT and FMCG were the only industries with negative average returns. Stocks in the same industry move together more (correlation 0.41 vs 0.25).
4. Daily returns have heavy tails (excess kurtosis 8.3). 5 of the 10 largest moves happened on 4 June 2024.
5. Volume spikes signal big moves: average absolute move 3.1% on spike days versus 1.1% normally.
6. Weekday effects and SMA crossover signals showed no real edge. Oversold (RSI below 30) stocks bounced slightly the next day.
7. Average daily return fell from 0.078% (2024) to 0.016% (2026).

## How to Run
1. Download the repository and keep the dataset file in the same folder as the notebook.
2. Install the libraries:
3. Install the libraries by running this command: `pip install pandas numpy matplotlib seaborn plotly scipy jupyter`
4. Open `INDIAN_STOCK_MARKET_ANALYSIS_IMPROVED.ipynb` in Jupyter and choose **Kernel > Restart & Run All**.

Note: the interactive Plotly charts do not display in GitHub's preview. Run the notebook locally or in Colab to use them.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, Jupyter Notebook

## Disclaimer
This project is for educational purposes only. Historical results do not guarantee future performance and are not investment advice.
