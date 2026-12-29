# PD - inventory-changes-information-asymmetry-informed-trading-patterns-kore (2015)

Paper: https://doi.org/10.19030/jabr.v31i2.9124

Paper claim (abstract/summary, unproven until replicated): In this paper, we examine how inventory changes are related to the trading patterns of foreign and institutional investors, especially in firms with information asymmetry. Prior researchers report that inventory changes could be associated with firm performance, earnings management, stock returns, and incentive contracts. In this study, we focus on the relationship between trading patterns of informed traders and changes in inventory, testing how inventory changes are associated with the investment decision-making of informed traders. After controlling for firm-specific factors, we find a significant relationship between changes in inventory and trading patterns of institutional and foreign investors. Under conditions of high information asymmetry, the negative relation between institutional trading and inventory changes is enhanced. However, the amounts invested by foreign traders are n

Prompt: Build and evaluate 'Inventory Changes With Information Asymmetry And Informed Trading Patterns In The Korean Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
