📘 Trader Behavior & Market Sentiment Analysis

👨‍💻 Candidate: Amit Shukla
📅 Date: October 2025
💼 Role: Junior Data Scientist – Trader Behavior Insights

------------------------------------------------------------
1. Introduction

The goal of this project is to analyze the relationship between trader behavior and market sentiment (Fear vs. Greed) using real trading data from Hyperliquid and the Bitcoin Market Sentiment Index.

By understanding how traders react to different sentiment phases, we uncover insights to guide smarter trading strategies and risk management.

------------------------------------------------------------
2. Datasets Overview

1. Historical Trader Data
   - Source: Hyperliquid Exchange
   - Columns: Timestamp, Closed PnL, Size USD, Side, Leverage

2. Bitcoin Fear & Greed Index
   - Columns: Date, Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

3. Final Merged Dataset
   - Merge Key: Date
   - Features: Sentiment, PnL, Trade Size, Side, Leverage

------------------------------------------------------------
3. Data Preparation

- Converted timestamps to datetime
- Extracted date for merge
- Cleaned numeric columns
- Simplified sentiment categories (Fear / Greed / Neutral)
- Merged on date

✅ Result: Clean, unified dataset aligning daily trades with sentiment phases

------------------------------------------------------------
4. Exploratory Data Analysis (EDA)

4.1 Average PnL by Sentiment
- Greed periods show higher average profits but more volatility
- Fear periods show lower profits but reduced losses

4.2 Total Volume by Sentiment
- Trade volume nearly doubles during Greed, showing higher confidence

4.3 Trade Frequency
- Greed periods record more trades, reflecting increased activity

4.4 Profitability by Side
- BUY trades outperform in Greed
- SELL trades slightly better in Fear

------------------------------------------------------------
5. Insights Summary

1. Traders are risk-seeking during Greed, cautious in Fear.
2. Greed leads to higher leverage, larger trade sizes, and higher volatility.
3. Fear leads to lower volume, fewer trades, and more consistency.
4. BUY trades benefit from Greed; SELLs from Fear.
5. Sentiment can serve as a risk-control signal.

------------------------------------------------------------
6. Recommendations

| Area | Recommendation |
|------|----------------|
| Risk Management | Adjust leverage based on sentiment spikes |
| Strategy | Use sentiment as predictive feature |
| Behavior Monitoring | Build dashboards to track trader vs. sentiment |
| AI Modelling | Predict trader PnL from sentiment + leverage |
| Allocation | Take controlled risks in Greed, diversify in Fear |

------------------------------------------------------------
7. Conclusion

Market sentiment strongly influences trader behavior. Integrating Fear & Greed indices into trading systems enables smarter risk and performance strategies.

------------------------------------------------------------
8. Repository Structure

ds_amit_shukla/
├── notebook_1.ipynb
├── csv_files/
│   ├── historical_data.csv
│   ├── fear_greed_index.csv
├── outputs/
│   ├── pnl_by_sentiment.png
│   ├── volume_by_sentiment.png
│   ├── frequency_by_sentiment.png
│   ├── pnl_by_side_and_sentiment.png
├── ds_report.pdf
└── README.md

------------------------------------------------------------
9. README Summary

Overview:
Explores trader behavior under Fear/Greed sentiment to guide trading intelligence.

Setup:
- Open `notebook_1.ipynb` in Google Colab
- Upload CSVs under `/csv_files/`
- Run all cells to generate outputs in `/outputs/`

Key Analyses:
- Average PnL by Sentiment
- Total Volume by Sentiment
- Trade Frequency
- PnL by Trade Side

Sample Insights:
- Higher leverage & volume in Greed
- Fear leads to consistent but smaller profits
- Sentiment affects risk-taking behavior

Report:
See `ds_report.pdf` for visuals and interpretations.