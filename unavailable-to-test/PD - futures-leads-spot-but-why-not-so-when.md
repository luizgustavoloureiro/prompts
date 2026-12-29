# PD - futures-leads-spot-but-why-not-so-when (2024)

Paper: https://doi.org/10.4038/cbj.v15i1.165

Paper claim (abstract/summary, unproven until replicated): The study empirically measures the average and time-varying contribution of the spot and futures market to the price discovery of benchmark Indian precious metals from June 2005 to March 2023. The two most popular precious metals in India, i.e., Gold and Silver, were selected for the study. The average contribution is measured through VECM (Vector Error Correction Model) and CFW (common factor weights). Additionally, for getting time-varying contribution, VECM is reformulated into state space form and Kalman filter and smoothening are applied for computing time-varying CFW. Findings reveal that price discovery depicts time-varying behaviour during the study period. While most of the time, futures lead the spot, in case of any shocking news, the spot market dominates the futures as noise trading happens in the futures market for both precious metals, i.e., Gold and Silver. Furthermore, fu

Prompt: Build and evaluate 'Futures Leads the Spot but Why not so When Market in Shocks? A Time-Varying Price Discovery of Indian Precious Metals' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
