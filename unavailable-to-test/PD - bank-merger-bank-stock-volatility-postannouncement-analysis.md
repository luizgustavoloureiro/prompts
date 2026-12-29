# PD - bank-merger-bank-stock-volatility-postannouncement-analysis (2004)

Paper: https://doi.org/10.1108/03074350410769010

Paper claim (abstract/summary, unproven until replicated): The collapse of the Malaysian exchange rate and the stock market during the Asian financial crisis had elevated uncertainties in the financial market and increased the instability of the bank stock returns. Whilst it is commonly known that the crisis rooted from a complex interplay of various factors, there seemed to exist some fundamental and systemic problems in the banking sector. Besides, the challenges from the wave of financial globalization also urged the authorities to conduct structural enhancement in the sector. This paper briefly outlined the main aspects of the Malaysian bank merger program, and tracked as well as evaluated the effects of the program on the volatility of the Malaysian bank stock returns. It was found that the proposed merger did bring about stability for the banks’ stock prices and returns, especially after the initial consolidation announcement of 29 July 19

Prompt: Build and evaluate 'Bank merger and bank stock volatility: a post‐announcement analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
