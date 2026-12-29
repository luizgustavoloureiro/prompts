# PD - some-tests-linear-asset-pricing-multivariate-normality (1985)

Paper: https://doi.org/10.1111/j.1936-4490.1985.tb00397.x

Paper claim (abstract/summary, unproven until replicated): The Sharpe‐Lintner and Black CAPM, with the CRSP equal or value‐weight index, are rejected in American markets during the period January 1956 to December 1980, using a new portfolio‐formation and ‐selection criterion and test statistic. The CAPM is also rejected on the Canadian market with the TSE 300 index or an equal‐weight index during the period January 1963 to December 1980. The rejection depends crucially on the ex ante portfolio‐formation procedure developed, but the study does demonstrate that rejection is possible using the new maximum‐likelihood tests. A replication of the Jobson‐Korkie American study on the Canadian market, without the special portfolio formation, shows that the CAPM are rejected in only one of three time‐periods. Résumé Les indices Sharpe‐Lintner et Black CAPM, ainsi que l'indice CRSP pondéré par rapport à la valeur ou non, sont rejetés dans les marchés améri

Prompt: Build and evaluate 'Some Tests of Linear Asset Pricing with Multivariate Normality' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
