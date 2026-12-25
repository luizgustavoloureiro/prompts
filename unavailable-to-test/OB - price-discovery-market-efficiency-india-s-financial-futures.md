# OB - price-discovery-market-efficiency-india-s-financial-futures (2023)

Paper: https://doi.org/10.18311/jbt/2023/34697

Paper claim (abstract/summary, unproven until replicated): This study offers a robust, long-term analysis of price discovery and the persisting lead-lag relationship between India’s equity futures and spot markets. Utilising monthly data from April 2005 to December 2022, it filters transient noise typically associated with high-frequency data. Information Share and Common Factor Weight methodologies within the Vector Error Correction (VEC) framework consistently reveal the dominance of futures markets in the price discovery process. The insights remain consistent across three distinct periods spanning the global financial crisis and the COVID-19 pandemic. The volatility dynamics and asymmetry effects in the Indian equity futures and spot markets using the Vector Error Correction - Exponential General Autoregressive Conditional Heteroskedastic (VEC-EGARCH) approach uncover notable asymmetry effects, signifying a strong market sensitivity to negat

Prompt: Build and evaluate 'Price Discovery and Market Efficiency in India's Financial Futures Market within the Derivatives Landscape: An Empirical Analysis' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
