# PD - understand-funding-liquidity-market-liquidity-regimeswitching-model (2021)

Paper: https://doi.org/10.1002/ijfe.2438

Paper claim (abstract/summary, unproven until replicated): We investigate the time‐varying relationship of funding liquidity (FL) and market liquidity (ML) in a Markov regime‐switching model. By using a comprehensive U.S. TRACE dataset, we provide strong evidence that FL and corporate bond ML are interlinked, and their impact on each other is highly regime‐dependent. We find that FL and ML exhibit a large‐and‐positive mutual impact when money market is tight and equity market is volatile. But in normal regimes, FL is found to have a negative impact on ML with a much smaller magnitude than those in stressed regimes. Furthermore, FL is more stable than ML with less regime changes. Our article offers insight on the important mechanism by which central banks can improve ML through the funding market.

Prompt: Build and evaluate 'Understand funding liquidity and market liquidity in a regime‐switching model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
