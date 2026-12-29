# PD - credit-default-swap-spreads-variance-risk-premia (2011)

Paper: https://doi.org/10.17016/feds.2011.02

Paper claim (abstract/summary, unproven until replicated): We find that firm-level variance risk premium, estimated as the difference between option-implied and expected variances, has a prominent explanatory power for credit spreads in the presence of market- and firm-level risk control variables identified in the existing literature. Such a predictability complements that of the leading state variable--leverage ratio--and strengthens significantly with lower firm credit rating, longer credit contract maturity, and model-free implied variance. We provide further evidence that: (1) variance risk premium has a cleaner systematic component and Granger-causes implied and expected variances, (2) the cross-section of firms&amp;amp;amp;#x27; variance risk premia seem to price the market variance risk correctly, and (3) a structural model with stochastic volatility can reproduce the predictability pattern of variance risk premia for credit spreads.

Prompt: Build and evaluate 'Credit Default Swap Spreads and Variance Risk Premia' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
