# Quantitative Analysis of Chinese Fund Managers

`Python` · `Fund Analysis` · `Portfolio Analytics` · `Performance Attribution` · `Regression`

This project evaluates the performance and investment behavior of Chinese mutual fund managers using publicly available fund holdings, NAV, and market benchmark data.

The full analytical report is available in Chinese:
[View Full Report](fund_manager_quant_analysis.pdf)

## Project Overview

The analysis examines whether fund performance can be explained by portfolio construction, stock selection, market exposure, and manager decision-making.

I reconstructed theoretical fund NAVs using disclosed top holdings and market indices, compared them with actual NAV movements, and evaluated fund performance across different market environments.

## Analytical Framework

- Reconstructed theoretical NAV using disclosed top holdings and benchmark indices
- Compared alternative benchmarks using mean squared error (MSE)
- Evaluated individual holdings by average return and volatility
- Compared fund performance with CSI 300, CSI 500, ChiNext and peer benchmarks
- Assessed performance consistency across different market conditions
- Applied quantitative attribution and regression-based methods to examine manager behavior

## Example Workflow

**Fund Holdings → NAV Reconstruction → Benchmark Matching → Risk/Return Analysis → Performance Comparison → Manager Evaluation**

## Selected Analysis

The project covers multiple fund managers and evaluates:

- Actual vs. reconstructed NAV performance
- Portfolio risk and stock-level volatility
- Benchmark-relative returns
- Downside resilience and performance consistency
- Stock-selection and market-timing characteristics

## Key Takeaway

The analysis showed that strong fund performance cannot be evaluated by return alone. Portfolio construction, volatility, benchmark exposure, and consistency across market regimes are critical for distinguishing persistent manager skill from short-term outperformance.

## Tools & Methods

Python · Pandas · NumPy · Statsmodels · Matplotlib · MSE · Regression · Rolling Analysis
