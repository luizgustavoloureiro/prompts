# OB - where-is-value-high-frequency-trading (2012)

Paper: https://doi.org/10.1142/s2010139212500140

Paper claim (abstract/summary, unproven until replicated): We analyze the impact of high frequency (HF) trading in financial markets based on a model with three types of traders: liquidity traders (LTs), professional traders (PTs), and high frequency traders (HFTs). Our four main findings are: (i) The price impact of liquidity trades is higher in the presence of the HFTs and is increasing with the size of the trade. In particular, we show that HFTs reduce (increase) the prices that LTs receive when selling (buying) their equity holdings. (ii) Although PTs lose revenue in every trade intermediated by HFTs, they are compensated with a higher liquidity discount in the market price. (iii) HF trading increases the microstructure noise of prices. (iv) The volume of trades increases as the HFTs intermediate trades between the LTs and PTs. This additional volume is a consequence of trades which are carefully tailored for surplus extraction and are neith

Prompt: Build and evaluate 'Where is the Value in High Frequency Trading?' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
