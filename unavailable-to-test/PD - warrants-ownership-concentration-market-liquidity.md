# PD - warrants-ownership-concentration-market-liquidity (2013)

Paper: https://doi.org/10.1108/03074351311306157

Paper claim (abstract/summary, unproven until replicated): Purpose Firms issuing equity securities for capital must recognize that this issuance may alter the ownership concentration of the firm. Through this change in ownership structure, the market liquidity of the firm's stock may also change, which has implications for the cost of equity capital and firm value. This paper aims to examine a specific security, the common stock purchase warrant, within this context. It also aims to posit that the decision to issue warrants has important implications for the firm's subsequent ownership structure and market liquidity. Design/methodology/approach The paper's unique dataset of warrant‐issuing firms tracks the warrants from their issue through to their exercise. Based on the study of SEOs by Kothare, the ownership concentration and market liquidity of the underlying stock prior to and following warrant exercises are measured. The paper examines the 

Prompt: Build and evaluate 'Warrants, ownership concentration, and market liquidity' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
