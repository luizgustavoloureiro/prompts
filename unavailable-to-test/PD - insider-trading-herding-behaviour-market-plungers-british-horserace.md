# PD - insider-trading-herding-behaviour-market-plungers-british-horserace (2002)

Paper: https://doi.org/10.1111/1468-0335.00285

Paper claim (abstract/summary, unproven until replicated): Crafts [N. F. R. Crafts (1985) Economica , 52 , 295—304] suggested that a pronounced shortening of bookmaker odds in horse–race betting markets could indicate the presence of insider traders. This paper uses the Shin [H. S. Shin (1993) Economic Journal , 103 , 1141—53] measure of the incidence of insider trading at the beginning of the betting period (opening prices) and at the end of it (starting prices) to distinguish the shortening of odds caused by insider trading from that caused by herding behaviour. It turns out that significant positive betting returns are achieved when shortening odds are accompanied by a rise in the Shin measure; when they are accompanied by a fall, returns are negative, suggesting herd behaviour.

Prompt: Build and evaluate 'Insider Trading, Herding Behaviour and Market Plungers in the British Horse–race Betting Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
