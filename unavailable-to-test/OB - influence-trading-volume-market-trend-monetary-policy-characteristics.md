# OB - influence-trading-volume-market-trend-monetary-policy-characteristics (2019)

Paper: https://doi.org/10.1515/phys-2019-0105

Paper claim (abstract/summary, unproven until replicated): The paper adopts the financial physics approach to investigate influence of trading volume, market trend, as well as monetary policy on characteristics of the Chinese Stock Exchange. Utilizing 1-minute high-frequency data at various time intervals, the study examines the probability distribution density, autocorrelation and multi-fractal of the Shanghai Composite Index. Our study finds that the scale of trading volume, stock market trends, and monetary policy cycles all exert significant influences on micro characteristics of Shanghai Composite Index. More specifically, under the conditions of large trading volumes, loose monetary policies, and downward stock trends, the market possesses better fitting on Levy’s distribution, the volatility self-correlation is stronger, and multifractal trait is more salient. We hope our study could provide better guidance for investment decisions, and f

Prompt: Build and evaluate 'The Influence of Trading Volume, Market Trend, and Monetary Policy on Characteristics of the Chinese Stock Exchange: An Econophysics Perspective' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
