# PD - determining-substitution-rate-between-incentive-stock-options-non (1994)

Paper: https://doi.org/10.2308/jata-6146854

Paper claim (abstract/summary, unproven until replicated): This paper develops a multi-lateral tax model that can be used to determine (1) the number of non-qualified stock options (NQOs) that will have the same after-tax cost to the firm as one incentive stock option (ISO), and (2) the number of NQOs that will provide the grantee with the same after-tax value as one ISO. The model is based on a characterization of the grantee's optimal behavior when the options grant is not completely hedged or diversified and the grantee is therefore not compensated for bearing the underlying stock's unsystematic risk. A key result of the model is that the tradeoff between ISOs and NQOs that the firm can offer and the minimum number of NQOs that the grantee will substitute for one ISO are functions of the grantee's ability to hedge or diversify the underlying stock's unsystematic risk. An application of the model provides a multi-lateral scenario in which some

Prompt: Build and evaluate 'Determining the Substitution Rate Between Incentive Stock Options and Non-Qualified Stock Options.' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
