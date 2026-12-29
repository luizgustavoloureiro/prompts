# PD - what-drives-firmlevel-stock-returns (2002)

Paper: https://doi.org/10.1111/1540-6261.00421

Paper claim (abstract/summary, unproven until replicated): I use a vector autoregressive model (VAR) to decompose an individual firm's stock return into two components: changes in cash‐flow expectations (i.e., cash‐flow news) and changes in discount rates (i.e., expected‐return news). The VAR yields three main results. First, firm‐level stock returns are mainly driven by cash‐flow news. For a typical stock, the variance of cash‐flow news is more than twice that of expected‐return news. Second, shocks to expected returns and cash flows are positively correlated for a typical small stock. Third, expected‐return‐news series are highly correlated across firms, while cash‐flow news can largely be diversified away in aggregate portfolios.

Prompt: Build and evaluate 'What Drives Firm‐Level Stock Returns?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
