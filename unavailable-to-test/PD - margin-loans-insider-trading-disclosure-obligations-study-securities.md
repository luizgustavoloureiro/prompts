# PD - margin-loans-insider-trading-disclosure-obligations-study-securities (2020)

Paper: https://doi.org/10.53637/jmry8469

Paper claim (abstract/summary, unproven until replicated): Complex legal issues arise when listed company personnel enter margin loans over company securities. Does insider trading occur on a forced sale of company securities if the borrower possesses inside information? If a material number of company securities may be subject to a forced sale, must the listed company disclose it to the market? Are company personnel obliged to inform a listed company they have a margin loan over company securities? There is significant variation in the manner in which listed companies address these issues, which include applying prohibitions, requiring approvals, and obliging notifications. This article undertakes a detailed study of the securities trading polices of the ASX 100 to analyse the ways in which listed companies treat margin loans over company securities. This article proposes law reform and the development of ‘best practice’ recommendations for the

Prompt: Build and evaluate 'Margin Loans, Insider Trading and Disclosure Obligations: A Study of the Securities Trading Policies of the ASX 100' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
