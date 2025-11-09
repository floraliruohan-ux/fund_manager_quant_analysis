# fund_manager_quant_analysis
This project conducts an empirical assessment of Chinese mutual fund managers’ performance and decision-making quality through quantitative attribution and regression-based modeling. The study applies rigorous econometric techniques to identify how market-timing and stock-selection skills contribute to fund performance under varying market conditions.

Using publicly available data from 2021–2024, I reconstructed theoretical Net Asset Values (NAVs) based on disclosed holdings and benchmark indices. I implemented the Treynor–Mazuy (TM) regression model and rolling-window analysis to quantify managers’ timing coefficients and selection effects, followed by a decomposition of returns into allocation and selection components. Volatility and consistency metrics were also analyzed to evaluate the persistence of performance over time.

Results indicate that excess returns primarily arise from security selection rather than timing skill. Managers who maintained consistent low-volatility strategies achieved superior long-term outcomes, underscoring the role of stable portfolio construction and disciplined decision-making in volatile markets.

Methods and Tools: Python (pandas, numpy, statsmodels, matplotlib); Treynor–Mazuy regression; performance attribution; volatility estimation; rolling-window evaluation.
File: fund_manager_quant_analysis.pdf — full analytical report (in Chinese) based on public market data and independently executed modeling.
