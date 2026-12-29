# PD - reformulated-asset-pricing-model-based-contrarian-strategies (2006)

Paper: https://doi.org/10.1108/10867370610711039

Paper claim (abstract/summary, unproven until replicated): Purpose Researchers have proposed characteristics‐based pricing models as an alternative to risk‐based pricing models. While supported empirically, these characteristic‐based models lack theoretical support. This paper seeks to reformulate an asset‐pricing model (RAPM) to demonstrate why firm characteristics help to explain stock returns. Design/methodology/approach The RAPM is grounded in an economic setting where two groups of agents hold different beliefs about firm fundamental values, and the more sophisticated group (rationals) adopts contrarian strategies against the naïve group (quasis). The model is derived in a static equilibrium within the consumption‐investment framework with heterogeneous agents. Findings The key theoretical result is a parsimonious equation of cross‐sectional expected returns that not only are specified by the traditional risk‐return relation, but also are d

Prompt: Build and evaluate 'A reformulated asset pricing model based on contrarian strategies' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
