
# Trader Performance vs Market Sentiment — Primetrade.ai Intern Assignment

## Setup
1. Install dependencies: pip install pandas matplotlib seaborn
2. Place fear_greed_index.csv and historical_data.csv in the same folder
3. Open analysis.ipynb in JupyterLab and run all cells

## Datasets
- fear_greed_index.csv — Bitcoin Fear/Greed index (2644 rows)
- historical_data.csv — Hyperliquid trader data (211,224 rows)

## Methodology
1. Loaded and cleaned both datasets (no missing values/duplicates found)
2. Merged datasets on date to align sentiment with trader activity
3. Created daily metrics: PnL, win rate, trade count, position size
4. Segmented traders into: Frequent/Infrequent, Winners/Losers, High/Low Size
5. Analyzed behavior and performance across Fear, Greed, Neutral days

## Key Insights
1. Fear days produce HIGHER avg PnL ($5185) than Greed ($4144) — counter-intuitive
2. Traders trade MORE frequently (105 vs 77 trades) with LARGER sizes on Fear days
3. Frequent traders earn 3x more than infrequent traders ($10,713 vs $3,541)
4. High position size traders earn 2x more than low size traders
5. 29 out of 32 traders are profitable — market is mostly winner-friendly

## Strategy Recommendations
1. Increase trade frequency and position size on Fear sentiment days
2. Stay consistently active — frequent trading strongly correlates with higher returns
