# Correlation Breakdown and Tail Hedging

How correlations across stocks, bonds, gold, high yield and emerging markets change in stress, how much they crash together, and what a 10% VXX and gold hedge sleeve does to a balanced portfolio.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Tail-Risk-Hedging/blob/main/tail_risk_hedging.ipynb)

## Data

Daily adjusted prices from Yahoo Finance, January 2018 (the start of the current VXX history) to 2024.

## What is inside

- 63-day average pairwise correlation
- Correlation heatmaps for the full period, the Covid crash and the 2022 rate shock
- Lower-tail Kendall tau (joint bottom-10% days)
- A 10% hedge sleeve of VXX and GLD, inverse-vol weighted on trailing 63-day volatility

## Results from the saved run

| | Ann. return | Ann. vol | Sharpe | Max drawdown |
| --- | --- | --- | --- | --- |
| Unhedged (50/25/15/10 SPY/TLT/HYG/EEM) | 8.1% | 12.6% | 0.68 | −25.1% |
| With 10% tail hedge | 7.7% | 10.9% | 0.73 | −23.2% |

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, seaborn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- Seven years includes only two real stress episodes.
- VXX decays steadily outside crises; the sleeve is mostly gold, which did the hedging here.

## License

MIT
