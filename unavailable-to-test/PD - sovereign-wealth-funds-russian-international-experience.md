# PD - sovereign-wealth-funds-russian-international-experience (2020)

Paper: https://doi.org/10.20896/saci.v7i4.789

Paper claim (abstract/summary, unproven until replicated): Taking the Russian and the International experience, the principal aim of this study is to analyse sovereign wealth funds critically. It remains well known that the Russian National Wealth Fund is vital in the macroeconomic policy of the Russian state. After the abolition of the Reserve Fund in 2018, the Russian National Wealth Fund has to solve a wide range of tasks. In this context, one can argue that the sovereign welfare fund is a specialised monetary fund used to stabilise the state budget when government revenues decline. The welfare fund is also used to finance government needs in the long-term period. The role of sovereign wealth funds is growing in the world. They accumulate large amounts of financial resources. Sovereign wealth funds are founded in such countries where the budget strongly depends on market factors. In most cases, these factors are global commodity prices. The f

Prompt: Build and evaluate 'Sovereign Wealth Funds: Russian and International Experience' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
