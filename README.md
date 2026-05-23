# Quant Risk Management

## Project Summary
This repository presents a market risk analysis workflow built around:
- cleaning a long-horizon price series,
- computing returns,
- removing bad ticks and extreme spikes,
- estimating standard risk metrics,
- constructing moving-average signals,
- measuring drawdown,
- and visualizing market behavior over time.

The project is designed to be portfolio-ready and interview-friendly. It shows both:
1. practical data cleaning discipline, and
2. standard quantitative risk management metrics used in finance.

## Core Workflow
1. Load and clean price data
2. Compute log returns
3. Filter extreme spikes and bad price ticks
4. Estimate risk metrics
5. Track cumulative performance and drawdowns
6. Detect moving-average crossings
7. Visualize the cleaned series and drawdown process

## Math Used

### 1. Log Return
For price series P_t, log return is:

r_t = log(P_t / P_{t-1})

### 2. Annualized Return
annual_return = mean(log_return) * 252

### 3. Annualized Volatility
annual_volatility = std(log_return) * sqrt(252)

### 4. Sharpe Ratio
Sharpe = (annual_return - risk_free_rate) / annual_volatility

In this project the risk-free rate is set to 0.

### 5. Value at Risk (VaR)
VaR_95 is the 5th percentile of daily log returns.

### 6. Conditional Value at Risk (CVaR)
CVaR_95 is the average return among all returns less than or equal to VaR_95.

### 7. Drawdown
If cumulative_t is cumulative return and peak_t is the running maximum, then:

Drawdown_t = cumulative_t / peak_t - 1

Max drawdown is the minimum drawdown over the sample.

## Data Cleaning Logic

### Spike Filter
Extreme log returns are removed using an IQR fence:

lower = Q1 - k * IQR
upper = Q3 + k * IQR

where k = 4.5 in this implementation.

### Rolling Median Filter
A price is removed if it deviates too far from the rolling median:
- above 3x the rolling median, or
- below 0.33x the rolling median

This helps eliminate clearly bad price ticks.

## Project Files
- risk_analysis.py — main quant risk management workflow
- research_notes.md — methodology and interpretation notes

## Outputs
- clean_dataset.csv
- printed summary table of risk metrics
- chart showing:
  - price,
  - 20-day moving average,
  - 60-day moving average,
  - crossings,
  - drawdown history

## Interview Positioning
This project demonstrates:
- market data cleaning,
- time series feature engineering,
- downside risk measurement,
- drawdown analysis,
- and practical visualization of risk signals.
