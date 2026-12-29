# PD - disclosure-policy-market-liquidity-impact-depth-quotes-order (2005)

Paper: https://doi.org/10.1506/eetm-falm-4kdd-9dt9

Paper claim (abstract/summary, unproven until replicated): This paper investigates the relation between disclosure policy and market liquidity. Our tests examine two key aspects of market liquidity, the effective bid‐ask spread and quoted depth, and how they relate to financial analysts' ratings of firms' disclosure policies. We introduce a method of combining order sizes and depth quotes to yield more precise estimates of effective spreads on trades likely constrained by quoted depth. We find that while firms with higher rated disclosures are charged lower effective spreads, they are also quoted lower depth, consistent with the notion that better disclosures reduce information asymmetry but also cause some liquidity suppliers to exit the market. Therefore, a simple examination of spreads and depths yields ambiguous inferences on the relation between disclosure policy and market liquidity. We resolve this ambiguity by estimating depth‐adjusted e

Prompt: Build and evaluate 'Disclosure Policy and Market Liquidity: Impact of Depth Quotes and Order Sizes*' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
