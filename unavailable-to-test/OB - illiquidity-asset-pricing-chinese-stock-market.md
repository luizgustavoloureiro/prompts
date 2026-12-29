# OB - illiquidity-asset-pricing-chinese-stock-market (2010)

Paper: https://doi.org/10.1108/20441391111092264

Paper claim (abstract/summary, unproven until replicated): Purpose Since illiquidity risk is one of the most important pricing factors of assets, the aim of this paper is to evaluate the suitability of proxies of illiquidity prevalent in the asset pricing literature and their explanatory power in asset pricing tests. Design/methodology/approach Using the available high‐frequency intra‐day data, the paper constructs some proxies of illiquidity as benchmarks and then evaluates proxies of illiquidity based on inter‐day data. Findings The empirical results provide convincing evidence that turnover is the most suitable proxy of illiquidity in the Chinese stock market. It is not only hghly related to intra‐day data‐based proxies of illiquidity but also completely superior to other measures of illiquidity in asset pricing tests. Originality/value First, the paper applies illiquidity measurements from microstructure theory and the available high‐frequen

Prompt: Build and evaluate 'Illiquidity and asset pricing in the Chinese stock market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
