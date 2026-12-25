# PD - price-extremes-asymmetric-dependence-structures-stock-returns-emerging (2021)

Paper: https://doi.org/10.1108/jes-10-2021-0507

Paper claim (abstract/summary, unproven until replicated): Purpose Equity research in experimental psychology reveals investors' overreactions to bad news events. This study of asymmetric price structures in equity markets investigates whether such behavior predicts stock returns in an emerging market of India. Design/methodology/approach The research decomposes Bombay Stock Exchange (BSE) Sensex returns into Extremely Positive Returns (EPR) and Extremely Negative Returns (ENR) based on extreme values at first and then tests their lead–lag relations. Findings The empirical finding is consistent with the existing evidence of asymmetric news effects on stock returns in India. In precise, ENR robustly predicts one-month-ahead EPR for the sample period from January 1991 to March 2020. This predictive power persists even in the presence of popular valuation ratios and business cycle variables. Practical implications The paper explains the rationale o

Prompt: Build and evaluate 'Price extremes and asymmetric dependence structures in stock returns: the emerging market evidence' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
