# OB - multiscale-relation-analysis-power-law-distribution-correlation-chines (2012)

Paper: https://doi.org/10.1108/03684921211275360

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to reveal the multi‐scale relation between power law distribution and correlation of stock returns and to figure out the determinants underlying capital markets. Design/methodology/approach The multi‐scale relation between power law distribution and correlation is investigated by comparing the original series with the special series. The eliminating intraday trend series approach developed by Liu et al. is utilized to analyze the effects of power law decay change on correlation properties, and shuffling series originated by Viswanathan et al. for the impacts of special type of correlation on power‐law distribution. Findings It is found that the accelerating decay of power law has an insignificant effect on correlation properties of returns and the empirical results indicate that time scale may also be an important factor maintaining power law property

Prompt: Build and evaluate 'Multi‐scale relation analysis of power law distribution and correlation in the Chinese stock market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
