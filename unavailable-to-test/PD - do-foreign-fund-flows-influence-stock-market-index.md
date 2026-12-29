# PD - do-foreign-fund-flows-influence-stock-market-index (2023)

Paper: https://doi.org/10.1177/21582440231201485

Paper claim (abstract/summary, unproven until replicated): This paper investigates the impact of foreign fund’ flow on the Indonesian stock index incorporating other variables, namely the international stock market, gold price, foreign exchange rate, and the oil price. GJR-GARCH (1,1) model is used to analyze daily time-series data on IDX, foreign fund flows, the S&P 500, and gold, currency, and oil prices from 2014 to 2019. There is an evidence of leverage effect. It means that there is an asymmetric news impact on the conditional variances. Currency and oil prices are the only variables to have an impact on the Indonesian stock market index, while the rest of the variables do not influence the index. The government may provide infrastructures to attract foreign investors. At the same time, the government has to issue the policy that will protect the economy from stock market shocks. Finally, investors may include gold in their portfolio to div

Prompt: Build and evaluate 'Do Foreign Fund Flows Influence the Stock Market Index? Evidence From Indonesia' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
