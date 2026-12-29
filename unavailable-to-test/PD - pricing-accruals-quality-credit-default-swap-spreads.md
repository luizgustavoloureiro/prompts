# PD - pricing-accruals-quality-credit-default-swap-spreads (2018)

Paper: https://doi.org/10.1111/acfi.12368

Paper claim (abstract/summary, unproven until replicated): We examine the association between accounting information risk, measured with accruals quality (AQ), and credit spreads, primarily measured with credit default swap (CDS) spreads. Theoretically, AQ measures the precision with which accruals map into cash flows. Better AQ implies a more precise estimate of future cash flows and, we predict, a reduction in credit spreads due to resulting lower uncertainty regarding the ability to meet debt interest and principal payments. In support of this hypothesis, we find a negative relationship between AQ and CDS spreads whereby better AQ is associated with lower CDS spreads. Additionally, we investigate the components of total AQ and find that innate AQ is more strongly associated with CDS spreads than is discretionary AQ. We further show that AQ moderates the market's pricing of earnings: the relationship between earnings and CDS spreads weakens as

Prompt: Build and evaluate 'The pricing of accruals quality in credit default swap spreads' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
