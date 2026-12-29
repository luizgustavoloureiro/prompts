# PD - intertemporal-price-discovery-between-stock-index-futures-spot (2020)

Paper: https://doi.org/10.1002/ijfe.1827

Paper claim (abstract/summary, unproven until replicated): This article utilizes high‐frequency 15‐s intraday data from September 2017 through to August 2018 to investigate price leadership dynamics between Kuala Lumpur index futures (FKLI) and its underlying spot market: FTSE Bursa Malaysia Kuala Lumpur Composite Index (FBM KLCI) in Bursa Malaysia. Harnessing the explanatory powers of Wavelet analysis, we employ Maximal Overlap Discrete Wavelet Transform to evaluate interdependence between contemporaneous futures and spot returns. We observe that price discovery between futures and spot markets at granular level is a scale‐dependent phenomenon. Moreover, we record a counter‐intuitive but not unprecedented evidence of futures market lagging the spot market in price formation. This discrepancy approaches convergence in 1–8 min. Our findings constitute evidence against the efficient market hypothesis and hint at opportunities for statistical arbit

Prompt: Build and evaluate 'Intertemporal price discovery between stock index futures and spot markets: New evidence from high‐frequency data' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
