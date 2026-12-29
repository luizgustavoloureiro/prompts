# PD - asymmetric-attention-stock-returns (2021)

Paper: https://doi.org/10.1287/mnsc.2019.3460

Paper claim (abstract/summary, unproven until replicated): This paper constructs a new measure of attention allocation by local investors relative to nonlocals using aggregate search volume from Google. We first present a conceptual framework in which local investors optimally choose to focus their attention on local stocks when they receive private news, leading to an asymmetric allocation of attention between local and nonlocal investors. Consistent with the main prediction of this framework, we find that firms attracting abnormally high asymmetric attention from local relative to nonlocal investors earn higher returns. A portfolio that goes long in stocks with high asymmetric attention and short in stocks with low asymmetric attention has an alpha of 32 basis points per month. The results are stronger for stocks with a greater degree of information friction. The new measure of asymmetric attention allows one to infer the arrival of unobservab

Prompt: Build and evaluate 'Asymmetric Attention and Stock Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
