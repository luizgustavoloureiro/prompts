# PD - take-over-announcements-insider-trading-activity-johannesburg-stock (1987)

Paper: https://doi.org/10.4102/sajbm.v18i4.1018

Paper claim (abstract/summary, unproven until replicated): The objective of this study was to carry out an investigation into the abnormal return behaviour of a sample of 50 acquired companies on the Johannesburg Stock Exchange during the period 1976-1985. Insiders appear to take market positions on prospective take-overs approximately 40 trading days before the announcement, and there appears to be uncontrolled abuse of insider trading rules in the 15 days immediately prior to the take-over announcement date. Legally defined insiders were not responsible for the abuse of inside information relating to the proposed take-overs. It would seem that substantial insider trading is carried out through third parties in order to escape detection of the authorities. The JSE appears to be inefficient in reacting to the public announcement of a planned take-over, and Section 233 of the Companies Act which regulates insider trading in South Africa is clearl

Prompt: Build and evaluate 'Take-over announcements and insider trading activity on the Johannesburg Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
