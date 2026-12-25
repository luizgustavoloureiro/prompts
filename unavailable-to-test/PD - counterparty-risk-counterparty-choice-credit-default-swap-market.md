# PD - counterparty-risk-counterparty-choice-credit-default-swap-market (2024)

Paper: https://doi.org/10.1287/mnsc.2023.4870

Paper claim (abstract/summary, unproven until replicated): We investigate how market participants price and manage counterparty credit risk using confidential trade repository data on single-name credit default swap (CDS) transactions. We find that counterparty risk has a modest impact on the pricing of CDS contracts but a large impact on the choice of counterparties. For contracts ineligible for central clearing, we show that market participants are significantly less likely to trade with counterparties whose credit risk is highly correlated with the credit risk of the reference entities and with counterparties whose credit quality is low. For clearable contracts, we find that nondealers are more likely to clear during a crisis and less likely to clear when the reference entity is a large U.S. dealer or a sovereign. This paper was accepted by Kay Giesecke, finance. Supplemental Material: The internet appendix and data are available at https://d

Prompt: Build and evaluate 'Counterparty Risk and Counterparty Choice in the Credit Default Swap Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
