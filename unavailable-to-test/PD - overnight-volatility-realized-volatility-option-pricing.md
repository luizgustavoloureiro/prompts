# PD - overnight-volatility-realized-volatility-option-pricing (2022)

Paper: https://doi.org/10.1002/fut.22330

Paper claim (abstract/summary, unproven until replicated): The equity market is not trading around the clock, and the overnight information has been proved be important for understanding pricing anomalies, improving volatility forecasting accuracy, and so forth. However, there is little research investigating its impact on option pricing. In this paper, we provide a framework that integrates intraday, overnight returns, and realized volatility simultaneously within an augmented Autoregressive Volatility model. The analytical option‐pricing formula for the new model is derived through the closed‐form moment generation function. The empirical results based on S&P 500 index options show that distinguishing the overnight component from daily returns has the potential capability to reduce the pricing errors, both in‐sample and out‐of‐sample.

Prompt: Build and evaluate 'Overnight volatility, realized volatility, and option pricing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
