# PD - what-drives-closedend-fund-discounts-evidence-covid19 (2023)

Paper: https://doi.org/10.1111/fima.12441

Paper claim (abstract/summary, unproven until replicated): Abstract This paper investigates the impact of the onset of the COVID‐19 pandemic in the United States on closed‐end fund (CEF) discounts. I show that CEF discounts increased after the onset of the COVID‐19 pandemic in the United States, while individual investor sentiment declined. Furthermore, CEFs with higher retail ownership had a larger discount increase, which suggests that individual investor sentiment is a potential contributor to CEF discounts. This finding seems less likely to be driven by rational channels or income‐driven fire sales, as shown by further analysis. Overall, the results shed light on the CEF discount puzzle using a new setting.

Prompt: Build and evaluate 'What drives closed‐end fund discounts? Evidence from COVID‐19' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
