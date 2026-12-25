# PD - evolving-liquidity-premium-retail-driven-corporate-bond-market (2026)

Paper: https://doi.org/10.1108/cfri-05-2025-0263

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to investigate the empirical relation between illiquidity and yield spread in China's corporate bond market. Design/methodology/approach We rely on panel regressions to identify the empirical relation between illiquidity and bond yield spread. Findings We find a significant liquidity discount instead of liquidity premium for corporate bonds traded in the exchange market in China prior to 2014. The discount becomes insignificant afterward and ultimately turns positive after 2018. By contrast, in the interbank market, the liquidity premium effect persists. We relate the liquidity discount in the exchange market to retail investors’ yield-chasing behavior. Originality/value This study is the first to document the significant liquidity discount in the exchange market for corporate bonds, in contrast to the liquidity premium in the interbank market. This study is also 

Prompt: Build and evaluate 'The evolving liquidity premium in a retail-driven corporate bond market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
