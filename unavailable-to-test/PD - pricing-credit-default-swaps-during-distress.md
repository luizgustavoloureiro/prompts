# PD - pricing-credit-default-swaps-during-distress (2006)

Paper: https://doi.org/10.5089/9781451865141.001

Paper claim (abstract/summary, unproven until replicated): Credit default swaps (CDS) provide the buyer with insurance against certain types of credit events by entitling him to exchange any of the bonds permitted as deliverable against their par value. Unlike bonds, whose risk spreads are assumed to be the product of default risk and loss rate, CDS are par instruments, and their spreads reflect the partial recovery of the delivered bond's face value. This paper addresses the implications of the difference between bond and CDS spreads and shows the extent to which the recovery assumption matters for determining CDS spreads. A no-arbitrage argument is applied to extract recovery rates from CDS and bond markets, using data from Brazil's distress in 2002-03. Results are related to the observation that preemptive restructurings are now more common than straight defaults in sovereign bond markets and that this leads to a decoupling of CDS and bond sp

Prompt: Build and evaluate 'The Pricing of Credit Default Swaps During Distress' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
