# Quant Risk Management Notes

## Purpose
The goal of this project is to take a raw historical price series and convert it into a clean, usable dataset for market risk analysis.

## Why this matters
Risk metrics are only meaningful if the underlying price series is reliable. A single bad price tick can distort:
- returns,
- volatility,
- VaR,
- CVaR,
- and drawdown.

So the project begins with cleaning before moving into risk estimation.

## Main Concepts

### Log Returns
Returns are measured using log differences because they are standard in quantitative finance and accumulate naturally over time.

### Outlier Handling
Two filters are used:
1. IQR-based filter on log returns
2. Rolling median filter on prices

This reduces the effect of obvious data errors and extreme spikes.

### Risk Metrics
The project computes:
- annualized return
- annualized volatility
- Sharpe ratio
- VaR at 95%
- CVaR at 95%
- max drawdown

### Signal Tracking
The 20-day and 60-day moving averages are added to show trend structure and crossing behavior in the price process.

## Key Message
This is not only a plotting script. It is a full workflow for turning raw price data into a cleaner, more interpretable risk dataset.
