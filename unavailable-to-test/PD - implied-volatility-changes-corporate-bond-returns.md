# PD - implied-volatility-changes-corporate-bond-returns (2023)

Paper: https://doi.org/10.1287/mnsc.2022.4379

Paper claim (abstract/summary, unproven until replicated): Corporate bonds with large increases in implied volatility over the past month underperform those with large decreases in implied volatility by 0.6% per month. In contrast to existing studies that show implied volatility changes carry information about fundamental news, our evidence suggests that implied volatility changes contain information about uncertainty shocks to the firm. Our results are consistent with the notion that informed traders with new information about firm risk prefer to trade in the option market and the corporate bond market underreacts to this information. This paper was accepted by Haoxiang Zhu, finance. Funding: We thank the Canadian Derivatives Institute for financial support. J. Cao and X. Zhan acknowledge generous financial support of the Research Grant Council of the Hong Kong Special Administrative Region, China [Grants GRF 14501720, 14500919]. Supplemental M

Prompt: Build and evaluate 'Implied Volatility Changes and Corporate Bond Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
