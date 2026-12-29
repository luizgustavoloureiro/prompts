# OB - algorithmic-trading-challenges-retail-investors-emerging-markets (2022)

Paper: https://doi.org/10.32996/jefas.2022.4.3.4

Paper claim (abstract/summary, unproven until replicated): Mixed views on automated trading in the extant literature lead to ongoing debates on algorithmic trading (AT) and high-frequency trading (HFT). This study elaborates on the rising ethical issues and regulatory challenges of algorithmic trading and high-frequency trading in emerging markets. While developed capital markets are dominated by institutional investors, emerging markets consist of a large proportion of retail investors who may suffer from aggravated liquidity asymmetry and stock price turbulence due to HFT and AT. Furthermore, we review current regulations of HFT in the U.S. and European markets and provide a framework of regulatory enforcements on AT and HFT for investor protection in emerging markets. This study cautions policymakers in emerging markets that legal and regulatory monitoring of AT and HFT activities is especially necessary.

Prompt: Build and evaluate 'Algorithmic Trading and Challenges on Retail Investors in Emerging Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
