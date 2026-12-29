# PD - information-credit-default-swap-volume (2016)

Paper: https://doi.org/10.1108/jdqs-03-2016-b0005

Paper claim (abstract/summary, unproven until replicated): This article examines the informational content of credit default swap (CDS) net notional for future stock and CDS prices. Using the information on CDS contracts registered in DTCC, a clearinghouse, I construct CDS-to-debt ratios from net notional, that is, the sum of net positive positions of all market participants, and total outstanding debt issued by the reference entity. Unlike the ratio using the sum of all outstanding CDS contracts, this ratio directly indicates how much of debt is insured with CDS and therefore, is a natural measure of investors’ concern on a credit event of the reference entity. Empirically, I find crosssectional evidence that the current increase in CDS-to-debt ratios can predict a decrease in stock prices and an increase in CDS premia of the reference firms in the next week. Greater predictability for firms with investment grade credit ratings or low CDS-to-de

Prompt: Build and evaluate 'The Information in Credit Default Swap Volume' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
