# OB - flash-boys-class-actions-civil-fraud-conspiracy-certifiability (2021)

Paper: https://doi.org/10.3138/ccar.v16i2.009

Paper claim (abstract/summary, unproven until replicated): The global COVID-19 pandemic has caused significant volatility in global stock markets, reigniting concerns around the regulation of high-frequency traders. High-frequency traders are electronic traders who use algorithms to execute hundreds of trades in the time it takes to blink an eye. Although some of these traders are harmless, others use their speed advantage to prey on ordinary investors, generating over $5 billion globally in increased trading costs. This article proposes that class action law could protect investors from predatory high-frequency trading behaviours where regulation falls short. Part A provides an overview of high-frequency trading, discussing both its purported market benefits as well as its harmful effects on investors and capital market volatility. Part B discusses the problem of regulators lagging behind in the complex high-frequency trading industry. It then 

Prompt: Build and evaluate 'Flash Boys Class Actions: Civil Fraud, Conspiracy, and the Certifiability of High-Frequency Trading Cases in Canada' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
