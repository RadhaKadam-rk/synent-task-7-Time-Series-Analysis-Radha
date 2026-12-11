# synent-task-7-Time-Series-Analysis-Radha
Task 7: Time Series Analysis (Stock Price Dataset)

Problem Statement
Financial market data is inherently sequential and influenced by long-term momentum, cyclical behavior, and short-term volatility. The objective of this project is to perform time series analysis on historical stock price data to uncover underlying trends, seasonal patterns, and price behavior over time.

Dataset Details<br>
• Dataset: Historical Stock Price Dataset<br>
• Description: Contains time-indexed daily trading records including Date, Open, High, Low, Close, Adj Close, and Volume.

Approach
1. Time-Series Indexing: Converted date strings into a DatetimeIndex, sorted chronologically, and checked for missing trading days.
2. Trend Analysis: Applied rolling moving averages (e.g., 30-day and 90-day moving averages) to smooth short-term noise and reveal long-term price direction.
3. Seasonality & Decomposition: Decomposed the series into trend, seasonal, and residual components to detect recurring cyclical patterns and volatility shifts.
4. Forecasting (Optional/Exploratory): Evaluated baseline forecasting behavior to project short-term price movement.

Results<br>
• Moving averages clearly highlighted major bullish and bearish trend reversals over the observed timeline.<br>
• Time series decomposition isolated recurring periodic fluctuations from overall market growth.<r>
• Trading volume spikes closely aligned with periods of sharp price volatility.
