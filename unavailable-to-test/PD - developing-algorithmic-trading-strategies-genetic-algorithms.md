# PD - developing-algorithmic-trading-strategies-genetic-algorithms (2024)

Paper: https://doi.org/10.32782/business-navigator.76-16

Paper claim (abstract/summary, unproven until replicated): The article presents a methodology for developing trading strategies based on genetic algorithms that use riskoriented metrics for optimization. Data from the Binance cryptocurrency exchange for 2021–2022 was used for development, and similar data for 2022–2024 was used for validation. The methodology was aimed to create the most effective combinations of two input and two output technical indicators. Based on the set of common indicators, all possible input and output signal combinations were generated, ensuring complete coverage of potential options. The total signal for each combination was calculated by summing the signals of individual indicators, which allowed determining the action (buy, hold, sell) at each moment based on the identified indicators. Several ratios (Sharpe, Sortino, Omega, maximum drawdown, and Calmar) assessed the effectiveness of each combination. These metrics a

Prompt: Build and evaluate 'DEVELOPING ALGORITHMIC TRADING STRATEGIES USING GENETIC ALGORITHMS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
