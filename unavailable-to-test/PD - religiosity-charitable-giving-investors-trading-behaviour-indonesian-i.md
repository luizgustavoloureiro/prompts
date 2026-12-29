# PD - religiosity-charitable-giving-investors-trading-behaviour-indonesian-i (2023)

Paper: https://doi.org/10.1007/s10551-023-05324-0

Paper claim (abstract/summary, unproven until replicated): This study examines retail investors’ trading behaviour and its determinants in the Indonesian Shari’ah stock market by mainly focusing on the religious practice-related factors in the form of sadaqah or charitable giving on individual investors’ trading behaviour. Contextually, the Islamic moral economy (IME) assumes a direct relationship between religiosity and sadaqah giving due to the falah (salvation) oriented individual objective function, which can be reached through doing ihsan (beneficence for equilibrium). The findings based on a questionnaire survey distributed to individual investors on Shari’ah Online Trading System (SOTS) delineate that religiosity, accounting information, neutral information, personal financial needs, and the sadaqah feature have significantly affected investors’ trading behaviour in which the sadaqah feature is positively correlated, while religiosity fac

Prompt: Build and evaluate 'Religiosity and Charitable Giving on Investors’ Trading Behaviour in the Indonesian Islamic Stock Market: Islamic vs Market Logic' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
