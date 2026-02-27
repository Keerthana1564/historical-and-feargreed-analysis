Trader Performance vs Market Sentiment Analysis
Objective

This project analyzes the relationship between Bitcoin market sentiment (Fear vs Greed) and trader performance on Hyperliquid.
The goal is to identify behavioral patterns and actionable trading insights based on sentiment regimes.

Datasets Used

Bitcoin Fear & Greed Index

Columns: timestamp, value, classification, date

Daily sentiment classification (Fear / Greed)

Hyperliquid Historical Trader Data

Includes account, execution price, size (USD), side, timestamp, closed PnL, etc.

Both datasets were aligned at a daily level using a common date column.

Methodology
1. Data Preparation

Cleaned column names

Converted timestamps to datetime

Created daily-level alignment

Merged trade data with sentiment classification

2. Feature Engineering

Created the following metrics:

Daily PnL per trader

Win rate per account

Trade frequency per day

Average trade size (USD)

Long/Short trade ratio

Trader segmentation:

Frequent vs Infrequent traders

Large vs Small position traders

Key Findings
1️⃣ Sentiment Impacts Profitability

Average PnL differs between Fear and Greed regimes, with Greed days showing improved performance and Fear days exhibiting higher downside volatility.

2️⃣ Behavioral Shift During Greed

Trading activity and directional bias (long exposure) increase during Greed periods, indicating sentiment-driven risk-taking behavior.

3️⃣ Segment Sensitivity

Frequent and large-position traders exhibit amplified performance swings during Fear periods, suggesting higher exposure to sentiment-driven volatility.

Strategy Recommendations
Strategy 1: Risk Adjustment During Fear

Reduce position size for large traders during Fear days to mitigate elevated downside volatility.

Strategy 2: Controlled Aggression During Greed

Allow increased trade frequency for frequent traders during Greed periods, while maintaining risk caps for less consistent participants.

How to Run

Install dependencies:

pandas
numpy
matplotlib
seaborn

Place both CSV files in the same directory as the notebook.

Run the notebook sequentially from top to bottom.
