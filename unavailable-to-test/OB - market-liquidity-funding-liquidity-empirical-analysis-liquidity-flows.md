# OB - market-liquidity-funding-liquidity-empirical-analysis-liquidity-flows (2020)

Paper: https://doi.org/10.1556/032.2020.00034

Paper claim (abstract/summary, unproven until replicated): One of the many consequences of financialization in the past decades has been the significant appreciation of the importance of financial markets' liquidity. In order to maintain financial stability, one must have a clear understanding of the sources of market liquidity (ML). A finer comprehension of liquidity and its direction would help policy makers in fine-tuning the current regulations while also identifying each of the elements that compose it. In this paper, a recursive vector autoregressive model is utilized to empirically analyze how to detect the causality relations between funding and ML in four post-communist countries (Czech Republic, Hungary, Slovakia and Poland). For the analyses freely accessible data on the balance sheets of aggregated banking sectors was utilized with the overall aim of finding a proxy for funding liquidity (FL) in every examined country. As a proxy for

Prompt: Build and evaluate 'Market liquidity and funding liquidity: Empirical analysis of liquidity flows using VAR framework' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
