# PD - surfing-money-tides-understanding-foreign-exchange-market-through (2004)

Paper: https://doi.org/10.1348/014466604322916024

Paper claim (abstract/summary, unproven until replicated): This study describes metaphorical conceptualizations of the foreign exchange market held by market participants and examines how these metaphors socially construct the financial market. Findings are based on 55 semi‐structured interviews with senior foreign exchange experts at banks and at financial news providers in Europe. We analysed interview transcripts by metaphor analysis, a method based on cognitive linguistics. Results indicate that market participants' understanding of financial markets revolves around seven metaphors, namely the market as a bazaar, as a machine, as gambling, as sports, as war, as a living being and as an ocean. Each of these metaphors highlights and conceals certain aspects of the foreign exchange market and entails a different set of implications on crucial market dimensions, such as the role of other market participants and market predictability. A correspon

Prompt: Build and evaluate 'Surfing the money tides: Understanding the foreign exchange market through metaphors' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
