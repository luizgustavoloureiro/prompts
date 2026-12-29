# OB - dark-side-speed-critical-analysis-cross-cutting-risks (2024)

Paper: https://doi.org/10.53555/kuey.v30i2.11276

Paper claim (abstract/summary, unproven until replicated): The digitization of global financial markets has catalyzed a paradigm shift from manual trading to High-Frequency Trading (HFT), characterized by hyper-speed execution, complex algorithms, and automated decision-making. While HFT is often lauded for enhancing market liquidity and narrowing bid-ask spreads, it simultaneously introduces a complex matrix of cross-cutting risks that threaten market integrity, investor confidence, and systemic stability. This research paper provides a critical, in-depth examination of the illicit typologies associated with HFT, specifically analyzing market manipulation techniques such as spoofing, wash trading, front-running, painting the tape, and insider trading. Furthermore, the study investigates the intersection of algorithmic trading with non-market risks, including cybercrime, flash crashes, and sophisticated money laundering schemes. By dissecting th

Prompt: Build and evaluate 'The Dark Side Of Speed: A Critical Analysis Of Cross-Cutting Risks In High-Frequency Trading And Regulatory Imperatives' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
