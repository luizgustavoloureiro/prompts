# PD - exploring-contingent-convertible-bond-alternatives-african-banks (2018)

Paper: https://doi.org/10.4102/sajems.v21i1.2286

Paper claim (abstract/summary, unproven until replicated): Background: A variant of the contingent convertible bond, first proposed in 2011, is investigated: the Call Option Enhanced Reverse Convertible (COERC). Although issued as a bond, it converts to new shareholder’s equity if a bank’s market share of capital falls below a pre-specified trigger point. Aim: COERCs avoid the problems with market-based triggers (e.g. sell-offs and death spirals) due to panic and market manipulation. Banks that issue COERCs have less incentive to choose investments that may be subject to large losses and disincentive problems, associated with the replenishment of shareholder’s equity after market declines (also known as debt overhang) are also avoided. Setting: Proposed amendments to the COERC structure are suggested for the African market. Methods: The data used were simulated, stylised values for a standard COERC. No market parameters are required, such as equ

Prompt: Build and evaluate 'Exploring contingent convertible bond alternatives for African banks' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
