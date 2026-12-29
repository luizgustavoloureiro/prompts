# PD - cross-section-expected-reit-returns (2003)

Paper: https://doi.org/10.1111/1540-6229.00073

Paper claim (abstract/summary, unproven until replicated): In this study, we examine the cross‐sectional determinants of expected REIT returns. We examine both the pre‐ and post‐1990 periods, since the structure of the REIT market changed substantially around 1990. The determinants of expected returns differ between the two subperiods. In the pre‐1990 subperiod, momentum, size, turnover and analyst coverage predict REIT returns. In the post‐1990 period, momentum is the dominant predictor of REIT returns. Given the strength of the momentum effect in the post‐1990 period, we examine it in great detail. For the whole period, and for the post‐1990 period where the momentum profit is strongest, our evidence is generally consistent with the studies on common stocks other than REITs. The only striking exception is that we find that momentum is stronger for the larger REITs rather than for the smaller REITs. In our multiple regressions that include the 

Prompt: Build and evaluate 'The Cross Section of Expected REIT Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
