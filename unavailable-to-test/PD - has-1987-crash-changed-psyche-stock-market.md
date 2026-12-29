# PD - has-1987-crash-changed-psyche-stock-market (2009)

Paper: https://doi.org/10.1108/14757700910959484

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to utilize the initial public offerings (IPO) market to research the effect the stock market crash of 1987 had on the market psyche. Design/methodology/approach The paper compares the number of IPOs, as well as accounting data during the years surrounding the 1987 crash to determine if there is a change in financial quality. The underwriting fee structure, underpricing and short term price changes during one year prior to and one year following the 1987 crash are examined, as well as the long term returns surrounding the crash. Findings The stock market crash of 1987 did change the market psyche in the short to medium term. Results show greater risk aversion in the post crash period, as evidenced by fewer IPOs from riskier firms. Pricing is found to be more rational – less one day run‐up, less upward adjustment from offering range, and less likely to 

Prompt: Build and evaluate 'Has the 1987 crash changed the psyche of the stock market?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
