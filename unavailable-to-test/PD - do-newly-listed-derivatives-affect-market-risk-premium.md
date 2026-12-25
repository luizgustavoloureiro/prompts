# PD - do-newly-listed-derivatives-affect-market-risk-premium (2000)

Paper: https://doi.org/10.1023/a:1009804325194

Paper claim (abstract/summary, unproven until replicated): This study examines the effects on the stock market unitary risk premium and volatility associated with the listing of stock and stock index derivatives in Switzerland. Based on a univariate GARCH (1,1) specification of the stock index variance and a time-varying unitary risk premium representation, we can reject the hypothesis that stock and stock index derivatives listings do not affect the total risk premium. Contrarily to previous empirical evidence, we find that derivatives listings affect both the conditional market returns’ variance and the unitary risk premium through structural shocks. The gradual market completion hypothesis is further corroborated in that, cumulatively, the three stock and stock index options futures derivatives listings reduced the unitary risk premium while the marginal impact of each successive listing decayed. JEL Classification: G12, G14.

Prompt: Build and evaluate 'Do Newly Listed Derivatives Affect the Market Risk Premium in a Thin Stock Market?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
