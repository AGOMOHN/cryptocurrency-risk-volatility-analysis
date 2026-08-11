# Cryptocurrency Market Risk & Volatility Analysis

## Project Overview

I developed this end-to-end cryptocurrency analytics project to examine market volatility, returns, risk, and investor sentiment across five major cryptocurrencies: Bitcoin (BTC), Ethereum (ETH), Binance Coin (BNB), Solana (SOL), and XRP.

The analysis covers market behaviour from 2020 to 2025 and combines Python-based data preparation and analysis with interactive Tableau dashboards. The project investigates differences in volatility across cryptocurrencies and explores how market sentiment relates to returns, volatility, and price behaviour.

## Business Questions

The analysis focuses on several key questions:

- How does volatility differ across major cryptocurrencies?
- Which cryptocurrencies exhibit the highest and lowest levels of market risk?
- How does investor sentiment relate to cryptocurrency returns?
- Does volatility change across Fear, Greed, and Neutral market conditions?
- How do cryptocurrency prices and market sentiment behave over time?
- What relationships exist between the returns of major cryptocurrencies?

## Tools & Skills

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Tableau
- Data Cleaning & Transformation
- Exploratory Data Analysis
- Time-Series Analysis
- Volatility Analysis
- Correlation Analysis
- Market Sentiment Analysis
- Data Visualization

## Dataset

The analysis combines historical cryptocurrency market data with market sentiment information.

The final analytical dataset contains market information for:

- Bitcoin (BTC)
- Ethereum (ETH)
- Binance Coin (BNB)
- Solana (SOL)
- XRP

The data was cleaned, transformed, and integrated in Python before being used for statistical analysis and Tableau visualization.

## Dashboard Pages

### 1. Volatility Analysis

This dashboard compares volatility across the five cryptocurrencies and examines how market risk changes over time.

![Volatility Analysis](Screenshots/volatility-analysis.png)

### 2. Sentiment & Market Behaviour Analysis

This dashboard explores the relationship between market sentiment, cryptocurrency returns, volatility, and price behaviour.

![Sentiment and Market Behaviour Analysis](Screenshots/sentiment-market-behaviour-analysis.png)

## Key Findings

- **Solana (SOL) recorded the highest average volatility at 111.66%**, making it the most volatile cryptocurrency among the five assets analyzed.

- **Bitcoin (BTC) recorded the lowest average volatility at 56.44%**, indicating comparatively lower price variability within the analyzed portfolio.

- Average volatility also remained substantial for **XRP (90.03%)**, **Ethereum (75.83%)**, and **BNB (71.09%)**, demonstrating considerable differences in risk across cryptocurrencies.

- The sentiment analysis shows that **Extreme Greed produced the highest displayed return at 27.07%**, followed by **Extreme Fear at 24.37%** and **Greed at 21.78%**.

- **Fear was associated with a negative return of -16.96%**, contrasting with the positive returns displayed for Neutral, Greed, Extreme Greed, and Extreme Fear conditions.

- Volatility was higher under the more extreme sentiment conditions shown in the dashboard, while **Neutral conditions displayed the lowest volatility**.

- The volatility time series demonstrates that cryptocurrency risk is not constant over time. Periods of pronounced volatility spikes are followed by comparatively calmer market conditions.

- The analysis highlights substantial differences in risk behaviour across cryptocurrencies, reinforcing the importance of considering volatility, market sentiment, and asset relationships when evaluating cryptocurrency portfolios.

## Project Structure

- `Data/` – cleaned analytical dataset
- `Notebooks/` – Python analysis and data preparation
- `Tableau/` – Tableau workbook containing the interactive dashboards
- `Screenshots/` – dashboard previews
- `Report/` – cryptocurrency analysis report

## What This Project Demonstrates

This project demonstrates practical experience in preparing and integrating financial datasets, performing exploratory and statistical analysis in Python, analyzing cryptocurrency volatility and market sentiment, and developing interactive Tableau dashboards to communicate complex market patterns.

It also demonstrates the ability to translate quantitative analysis into clear insights that can support risk assessment and data-driven investment analysis.
