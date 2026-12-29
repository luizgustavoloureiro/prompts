# PD - disclosure-insider-trading-making-securities-market (2000)

Paper: https://doi.org/10.83842/n0d9tz80

Paper claim (abstract/summary, unproven until replicated): Korean capital market law developed within a bank centred financial system, yet the growth of listed equity, the creation of KOSDAQ in 1996 and the opening to foreign investors after 1992 forced a transition from developmental allocation of securities business toward investor protection through disclosure and market integrity rules. This paper examines the Securities Exchange Act of 1962 as reconstructed by amendments of the 1980s and 1990s, the legal treatment of insider trading and market manipulation, and the institutional division of authority among the exchange, dealer associations and financial supervisors (Organisation Economic Co-operation, 1996). It argues that disclosure doctrine became effective only when continuous reporting, audit certification and sanctions for false statements were connected to practical trading consequences, including suspension and delisting. The crisis 

Prompt: Build and evaluate 'Disclosure, Insider Trading and the Making of a Securities Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
