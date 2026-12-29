# PD - do-corporate-social-responsibility-ratings-affect-credit-default (2018)

Paper: https://doi.org/10.1002/csr.1709

Paper claim (abstract/summary, unproven until replicated): We examine the impact of a corporate social responsibility (CSR) rating announcement on the credit default swap (CDS) spreads of European firms. Our results indicate that a CSR rating upgrade leads to an immediate and significant decrease in CDS spreads of rated firms. In contrast, CSR rating downgrades do not have a significant immediate impact on the CDS market. Additionally, better CSR ratings, in terms of both the overall score and the scores for the three main CSR pillars (economic, environmental, and social), lead to lower CDS spreads. Therefore, we document that the CSR rating is a measure of CSR performance that affects market CDS prices. Our findings are consistent with the risk mitigation view, highlighting the benefits derived from CSR commitment. Consequently, CSR engagement can function as a tool for improving firm's creditworthiness. This result may provide an incentive to 

Prompt: Build and evaluate 'Do corporate social responsibility ratings affect credit default swap spreads?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
