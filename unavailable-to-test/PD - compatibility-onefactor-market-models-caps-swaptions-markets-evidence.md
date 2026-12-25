# PD - compatibility-onefactor-market-models-caps-swaptions-markets-evidence (2007)

Paper: https://doi.org/10.1002/fut.20301

Paper claim (abstract/summary, unproven until replicated): This study examines the dynamic hedging performance of the one‐factor LIBOR and swap market models in both caps and swaptions markets, using a procedure similar to the way that these models are used in practice. The effects of different calibration methods on model performance are investigated as well. The LIBOR market models and the swap market models are calibrated to the cross‐sectional Black implied volatilities for caps and swaptions respectively; the test is based on their effectiveness in hedging floors and swaptions that are not used in the calibration. We find that the LIBOR market models outperform the swap market models in hedging floors and perform as well as the swap market models in hedging swaptions. Our results also show that incorporating a humped volatility structure into these models does not significantly improve their hedging performance. © 2008 Wiley Periodicals, In

Prompt: Build and evaluate 'The compatibility of one‐factor market models in caps and swaptions markets: Evidence from their dynamic hedging performance' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
