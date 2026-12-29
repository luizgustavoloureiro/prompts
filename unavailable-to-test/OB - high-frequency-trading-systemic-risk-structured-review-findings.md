# OB - high-frequency-trading-systemic-risk-structured-review-findings (2020)

Paper: https://doi.org/10.1515/roe-2020-0028

Paper claim (abstract/summary, unproven until replicated): A wider use of technology has contributed to the rapid growth of trading in stock markets in the last decades, resulting in an increase in the number of participants and a sharp decline in the price of information. High-frequency trading could be seen as a manifestation of this development. A review of the main findings in the academic literature leads to the identification of four main systemic vulnerabilities related to high-frequency trading: (i) adverse selection in orders, with the potential of crowding-out non-HFT market makers in times of stress; (ii) correlation of positions and herd behaviour; (iii) market power that, via technological costs, may impose barriers to entry; and (iv) negative contribution, in some circumstances, to price discovery. The first vulnerability could create systemic risk and several scholars have discussed the introduction of a limit in the speed of trad

Prompt: Build and evaluate 'High-Frequency Trading and Systemic Risk: A Structured Review of Findings and Policies' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
