# OB - enhancing-empirical-asset-pricing-models-computational-approach-cleani (2025)

Paper: https://doi.org/10.54254/2753-8818/2025.21051

Paper claim (abstract/summary, unproven until replicated): This article discusses the problems and possible solutions for HFT data in empirical asset price models. The Capital Asset Pricing Model (CAPM) and Fama-French three-factor model are validated with high-frequency data before and after cleaning the data using advanced outlier detection methods. It use the compute tools like Isolation Forest, DBSCAN, and RPCA to spot and correct the inaccurate data points that often distort financial models. Models accuracy and robustness were improved dramatically following the data cleaning, with CAPM and Fama-French models receiving an accuracy enhancement of 0.75 to 0.89 and 0.78 to 0.85, respectively. The paper also examines classical data cleaning processes versus computational methods and the efficiency of the latter. The impact for financial modeling and asset management is far-reaching, with a message that better data means better choices and more

Prompt: Build and evaluate 'Enhancing Empirical Asset Pricing Models: A Computational Approach to Cleaning High-Frequency Trading Data Using Outlier Detection Algorithms' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
