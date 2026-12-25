# PD - investor-sentiment-uncertainty-stock-market-yields (2024)

Paper: https://doi.org/10.62051/yezxs519

Paper claim (abstract/summary, unproven until replicated): Due to internal and external events, the stock market will fluctuate frequently, which makes investors face the uncertainty of the stock market. However, the majority of investors in Chinese stock market are retail investors. As an important investor noise, investors will make irrational investment behavior when the uncertainty is high. Therefore, it is necessary to analyze the correlation between uncertainty, investor sentiment and the stock market yield. Based on this, this paper chooses the Shanghai Composite Index as the research object, and uses a simple time series prediction regression to explore the prediction ability of investor sentiment to predict the cumulative excess returns of the future stock market under different degrees of stock market uncertainty. The empirical results suggest that investor sentiment, amid high stock market uncertainty, will lead to greater mispricing,

Prompt: Build and evaluate 'Investor sentiment, Uncertainty, and Stock-market yields' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
