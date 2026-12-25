# PD - does-chinas-stock-market-volatility-affect-agricultural-loan (2024)

Paper: https://doi.org/10.24294/jipd9227

Paper claim (abstract/summary, unproven until replicated): This study uses a Time-Varying Parameter Stochastic Volatility Vector Autoregression (TVP-SV-VAR) model to conduct an empirical analysis of the dynamic effects of China’s stock market volatility on the agricultural loan market and its channels. The results show that the relationship between stock market and agricultural loan market volatility is time varying and is always positive. The investor sentiment is a major conduit through which the effect takes place. This time-varying effect and transmission mechanism are most apparent between 2011 and 2017 and have since waned and stabilized. These have significant implications for the stable and orderly development of the agricultural loan market, highlighting the importance of the sound financial market system and timely policy, better market monitoring and early warning system and the formation of a mature and sound agricultural credit mech

Prompt: Build and evaluate 'Does China’s stock market volatility affect agricultural loan market volatility?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
