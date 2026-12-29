# OB - high-frequency-trading-its-role-fragmented-markets (2017)

Paper: https://doi.org/10.1057/s41265-016-0030-6

Paper claim (abstract/summary, unproven until replicated): Securities trading underwent a major transformation within the last decade. This transformation was mainly driven by the regulatory induced fragmentation and by the increase of high-frequency trading (HFT). On the basis of the electronic market hypothesis, which poses that coordination costs decline when markets become automated, and the efficient market hypothesis in its semi-strong form, we study the effect of HFT on market efficiency in the European fragmented market landscape. In doing so, we further incorporate the realm of financialization, which criticizes the increase in transaction speed. By conducting a long-term analysis of CAC 40 securities, we find that HFT increases market efficiency by leveling midpoints between Euronext Paris and Bats Chi-X Europe. On the basis of a crosscountry event study, we analyze the effect of the German HFT Act. We observe that the midpoint dispers

Prompt: Build and evaluate 'High-Frequency Trading and its Role in Fragmented Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
