# PD - anomalies-stock-returns-australian-evidence (2009)

Paper: https://doi.org/10.1111/j.1467-629x.2009.00298.x

Paper claim (abstract/summary, unproven until replicated): Prior research has identified the existence of several cross‐sectional patterns in equity returns, commonly referred to as effects. This paper tests for the existence of a number of well‐known effects using data from the Australian equities market. Specifically, we investigate the size effect, book‐to‐market effect, earnings‐to‐price effect, cashflow‐to‐price effect, leverage effect and the liquidity effect. An additional aim of this paper is to investigate the capability of the Fama–French model in explaining any observed effects. We document a size, book‐to‐market, earnings‐to‐price and cashflow‐to‐price effect but fail to find evidence of a leverage or liquidity effect. Although our findings indicate that the Fama–French model can partially explain some of the observed effects, we conclude that its performance is less than satisfactory in Australia.

Prompt: Build and evaluate 'Anomalies and stock returns: Australian evidence' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
