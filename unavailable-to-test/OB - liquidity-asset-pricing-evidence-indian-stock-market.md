# OB - liquidity-asset-pricing-evidence-indian-stock-market (2020)

Paper: https://doi.org/10.46281/ijfb.v4i1.604

Paper claim (abstract/summary, unproven until replicated): In this research article, we present a liquidity premium based asset pricing model and test it in the Indian stock market. Using high-frequency data of stocks listed in the National Stock Exchange, we show that observed illiquidity has a significant negative impact on realized stock returns even after controlling for the up and down market, volatility, and effects of derivatives trading. The illiquidity measure is modified for its time variations, and then the modified measure is used to assess its impact on returns. Using a cross-section of stocks, we show the year wise results of the model and extend it to show that it has some role in explaining returns across industries. Findings show that the down market has contemporaneous systematic risk at higher levels, and the market risk premium is higher in down markets. Finance, utility and real estate sector companies have higher systematic

Prompt: Build and evaluate 'Liquidity and Asset Pricing: Evidence from Indian Stock Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
