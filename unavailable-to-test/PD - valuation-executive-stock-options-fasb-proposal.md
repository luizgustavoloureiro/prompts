# PD - valuation-executive-stock-options-fasb-proposal (1991)

Paper: https://doi.org/10.2308/tar-9605072959

Paper claim (abstract/summary, unproven until replicated): The article applies the Financial Accounting Standards Board (FASB)'s proposal to a random sample of firms that granted stock options in order to assess the impact of the related compensation expense on operating income in the United States. Under existing generally accepted accounting principles, no compensation expense is recorded for executive stock options (ESOs) if the exercise price on the date of grant is equal to the market price of the stock. Similarly, only negligible compensation expense tends to be recorded if the exercise price on the date of grant is less than the market price of the stock. The inadequacy of this method has led the FASB to consider a proposal to measure compensation related to grants of ESOs at their fair values, with a lower bound constraint. It would seem natural to use the continuous-dividend version of the B-S model for firms that pay cash dividends and

Prompt: Build and evaluate 'Valuation of Executive Stock Options and the FASB Proposal.' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
