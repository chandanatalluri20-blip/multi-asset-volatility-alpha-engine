# Multi-Asset Volatility & Alpha Signal Engine

A Python-based quantitative finance project that explores volatility modelling, momentum-based asset selection, portfolio risk management, and transaction-cost-aware backtesting across multiple ETFs.

## Project Overview

This project analyses four ETFs representing different asset classes:

- **TLT** – Long-term US Treasury bonds
- **LQD** – Investment-grade corporate bonds
- **SPY** – US equities
- **GLD** – Gold

Using approximately 10 years of historical daily price data, the project builds and evaluates momentum strategies with volatility-based exposure management.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- yfinance
- Statsmodels
- ARCH

## Methodology

### 1. Data Collection and Processing
- Downloaded historical daily ETF price data using yfinance.
- Calculated daily log returns.
- Performed descriptive statistical analysis and data-quality checks.

### 2. Volatility Modelling
- Applied GARCH(1,1) modelling to fixed-income ETFs (TLT and LQD).
- Used EWMA volatility forecasting.
- Analysed rolling annualized volatility.

### 3. Momentum Strategy
- Tested 63-day, 126-day, and 252-day momentum signals.
- Selected the top two ETFs based on lagged momentum signals.
- Applied a one-period signal lag to reduce look-ahead bias.

### 4. Portfolio Risk Management
- Applied a 10% annualized target-volatility framework.
- Capped portfolio exposure at 1.5x.
- Used EWMA volatility estimates for exposure scaling.

### 5. Backtesting and Evaluation
- Compared strategy performance against an equal-weight benchmark.
- Evaluated CAGR, annualized volatility, Sharpe ratio, and maximum drawdown.
- Included transaction costs using exposure-adjusted portfolio turnover.
- Tested performance across different momentum windows.
- Performed a chronological 70/30 training/testing evaluation.

## Final Performance

The following results use the corrected transaction-cost calculation with an assumed one-way transaction cost of 0.10%.

| Metric | 252-Day Strategy | Equal-Weight Benchmark |
|---|---:|---:|
| CAGR | 5.28% | 6.50% |
| Annualized Volatility | 10.13% | 9.39% |
| Sharpe Ratio | 0.51 | 0.67 |
| Maximum Drawdown | -27.85% | -23.70% |

### Training and Testing Results

| Metric | Training Strategy | Testing Strategy |
|---|---:|---:|
| CAGR | 2.56% | 11.91% |
| Annualized Volatility | 9.98% | 10.48% |
| Sharpe Ratio | 0.25 | 1.07 |
| Maximum Drawdown | -27.85% | -15.15% |

The strategy underperformed the benchmark during the training period. During testing, it achieved stronger CAGR and Sharpe ratio, while its maximum drawdown remained higher.

## Key Findings

- The 252-day momentum window performed best among the tested momentum periods in the historical comparison.
- Transaction costs materially affected strategy performance.
- After exposure-adjusted transaction costs, the strategy underperformed the equal-weight benchmark over the full evaluation period.
- Testing results were stronger than training results, highlighting the importance of out-of-sample evaluation.

## Limitations

- Historical performance does not guarantee future results.
- Transaction costs are based on an assumed rate, not actual broker quotes.
- The testing period is relatively short.
- Momentum parameters were explored using historical data, so parameter-selection bias is possible.
- Backtest results are sensitive to modelling assumptions and market conditions.

## How to Run

1. Open the notebook `multi_asset_volatility_alpha_engine.ipynb` in Google Colab.
2. Run the installation cell to install the required libraries.
3. Execute the notebook cells sequentially.
4. The notebook downloads historical data, performs modelling, and generates backtesting results and visualizations.

## Project Objective

The objective was to apply Python programming and quantitative financial analysis techniques to explore multi-asset volatility, momentum signals, portfolio exposure management, and realistic strategy evaluation.

---

**Disclaimer:** This project is for educational and research purposes only. It does not constitute investment advice.
