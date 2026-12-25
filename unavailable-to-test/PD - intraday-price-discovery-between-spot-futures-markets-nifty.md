# PD - intraday-price-discovery-between-spot-futures-markets-nifty (2022)

Paper: https://doi.org/10.1155/2022/2164974

Paper claim (abstract/summary, unproven until replicated): The current study investigates the intraday dynamics of futures and spot markets in India. By analyzing one‐minute data of Nifty 50 and the associated futures index, the study finds that both the markets are cointegrated. The results of the VECM reveal that any disequilibrium between the spot and futures market is restored by the spot market. Granger causality tests reveal that the spot and futures markets have a bidirectional causal relationship. Common factor weights and Hasbrouck’s information share (IS) reveal the greater role of the futures market in price discovery. Gonzalo and Granger's common factor model indicates that the permanent factor is made up of futures series only. Using the BEK‐GARCH model, we found two‐way volatility spillovers between the spot and futures markets. The futures market is found to have a greater impact in terms of volatility spillovers also. The finding

Prompt: Build and evaluate 'Intraday Price Discovery between Spot and Futures Markets of NIFTY 50: An Empirical Study during the Times of COVID‐19' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
