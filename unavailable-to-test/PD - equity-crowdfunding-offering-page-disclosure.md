# PD - equity-crowdfunding-offering-page-disclosure (2023)

Paper: https://doi.org/10.2308/jfr-2021-011

Paper claim (abstract/summary, unproven until replicated): This paper provides descriptive evidence about how startup firms communicate with investors on their Regulation Crowdfunding offering page. I find evidence, consistent with prior theory about processing costs and information salience, that a firm’s prior revenues relate strongly to the discussion of financial information on its offering page. This runs counter to indications from Reg CF founders that they think financial information is of less importance to these investors than other information about the company. Consistent with founder beliefs that investors place little weight on firm financials, I find no consistent relation between financial disclosure and a firm meeting its offering goal. Offering success appears more closely related to other elements of disclosure that tell the “story” of the company. The results of this paper can help inform future research in the crowdfunding sp

Prompt: Build and evaluate 'Equity Crowdfunding and Offering Page Disclosure' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
