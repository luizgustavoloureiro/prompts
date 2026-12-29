# PD - forecasting-financial-market-volatility-based-social-media-sentiment (2025)

Paper: https://doi.org/10.54254/2754-1169/2026.ld31028

Paper claim (abstract/summary, unproven until replicated): Predicated on a critical review of the Efficient Market Hypothesis within the modern financial landscape, this research supposes that social media functions work as a barometer of public sentiment, conveying emotional data that potentially possesses predictive utility for the financial market volatility. Research using the S&P 500 index and text-sensitive stocks as the study objects, this paper analyzes Twitter text data from 2021–2022. By consolidating econometric GARCH-type models with machine learning techniques (LSTM and XGBoost), the study performs sentiment quantification and forecasts market volatility. The study reveals that traditional econometric methods are unable to identify the predictive link between market sentiment and volatility. However, the LSTM model outperforms conventional GARCH (1,1) and GARCH-X models by capturing nonlinear relationships and effectively extracting

Prompt: Build and evaluate 'Forecasting Financial Market Volatility Based on Social Media Sentiment' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha).
