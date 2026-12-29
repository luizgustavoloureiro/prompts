# PD - valuation-credit-default-swaptions-credit-default-index-swaptions (2009)

Paper: https://doi.org/10.1142/s0219024909005579

Paper claim (abstract/summary, unproven until replicated): The paper provides simple and rigorous, albeit fairly general, derivations of valuation formulae for credit default swaptions and credit default index swaptions. Results of this work cover as special cases the pricing formulae derived previously by Jamshidian [Finance and Stochastics8 (2004) 343–371], Pedersen [Quantitative Credit Research (2003)], Brigo and Morini (2005), and Morini and Brigo (2007). Most results presented in this work are completely independent of a particular convention regarding the specification of the fee and protection legs and thus they can also be used for valuation of other credit derivatives that exhibit similar features (for instance, options on CDO tranches). The main tools are a judicious choice of the reference filtration and a suitable specification of the risk-neutral dynamics for the pre-default (loss-adjusted) fair market spread.

Prompt: Build and evaluate 'VALUATION OF CREDIT DEFAULT SWAPTIONS AND CREDIT DEFAULT INDEX SWAPTIONS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
