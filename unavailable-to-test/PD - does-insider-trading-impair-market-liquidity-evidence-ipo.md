# PD - does-insider-trading-impair-market-liquidity-evidence-ipo (2004)

Paper: https://doi.org/10.1017/s0022109000003872

Paper claim (abstract/summary, unproven until replicated): We test the hypothesis that insider trading impairs market liquidity by analyzing intraday trades and quotes around 1,497 IPO lockup expirations in the period 1995–1999. We find that, while lockup expirations are associated with considerable insider trading for some IPO firms, they have little effect on effective spreads. By contrast, two other liquidity measures, quote depth and trading activity, improve substantially. In the 23% of lockup expirations where insiders disclose share sales, spreads actually decline. These findings indicate that a large body of well-informed, blockholding insider traders can enter a market from which they had previously been absent, and substantially change trading volume and share price without impairing market liquidity.

Prompt: Build and evaluate 'Does Insider Trading Impair Market Liquidity? Evidence from IPO Lockup Expirations' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
