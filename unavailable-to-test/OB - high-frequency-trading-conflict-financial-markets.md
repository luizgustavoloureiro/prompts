# OB - high-frequency-trading-conflict-financial-markets (2017)

Paper: https://doi.org/10.1057/s41265-016-0031-5

Paper claim (abstract/summary, unproven until replicated): The last few decades has seen an ever-increasing growth in the way activities are productized and associated with a financial cost. This phenomenon, termed financialization, spans all areas including government, finance, health and manufacturing. Recent developments within finance over that past decade have radically altered the way trading occurs. This paper analyses high-frequency trading (HFT) as a necessary component of the infrastructure that makes financialization possible. Through interviews with HFT firms, a software vendor, regulators and banks, the effects of HFT on market efficiency, and its impact on costs to long-term investors are explored. This paper contributes to the literature by exploring the conflict that exists between HFT and traditional market makers in today's fragmented markets. This paper argues that society should be unconcerned with this conflict and should in

Prompt: Build and evaluate 'High-Frequency Trading and Conflict in the Financial Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
