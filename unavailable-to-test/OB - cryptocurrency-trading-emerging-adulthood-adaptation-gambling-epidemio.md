# OB - cryptocurrency-trading-emerging-adulthood-adaptation-gambling-epidemio (2026)

Paper: https://doi.org/10.1007/s10899-026-10526-y

Paper claim (abstract/summary, unproven until replicated): Crypto-asset speculation and high-frequency trading have emerged as areas of interest in behavioral addictions because of their similarities with gambling and the reported presentation of harmed individuals at treatment services. Many of these people are younger and this leads to consideration as to why these new digital markets might be particularly attractive to this demographic group. Here we propose a conceptual framework based on Korn and Shaffer’s (1999) gambling epidemiological model to elucidate the specific vulnerability of emerging adults. Using the epidemiological triad, we analyze: (1) the Host, characterized by neurobiological asynchrony, individual differences in impulsivity and sensation seeking, Fear of Missing Out, and cognitive biases that predispose individuals to risk; (2) the Agent, where platforms implement a predatory architecture based on gamblification, variable-

Prompt: Build and evaluate 'Cryptocurrency Trading in Emerging Adulthood: An Adaptation of the Gambling Epidemiological Model' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
