# PD - impact-stablecoins-bitcoin-returns-empirical-analysis-based-var (2025)

Paper: https://doi.org/10.54097/1yfpf608

Paper claim (abstract/summary, unproven until replicated): Bitcoin’s price dynamics are influenced by both internal factors (e.g., supply shocks, investor sentiment) and external drivers, among which the stability of stablecoins has attracted increasing academic and regulatory attention. This paper investigates the effect of stablecoin peg deviations (USDT and USDC) on Bitcoin returns using daily data from January 2020 to August 2025. Based on a vector autoregression (VAR) framework, we conduct unit root tests, lag order selection, model estimation, Granger causality tests, and impulse response analysis. Results show that both Bitcoin returns and stablecoin deviations exhibit strong short-term inertia. USDT and USDC deviations significantly Granger-cause Bitcoin returns, whereas the reverse causality is weaker. Impulse responses indicate that stablecoin deviations first produce positive shocks to Bitcoin returns, followed by negative corrections

Prompt: Build and evaluate 'The Impact of Stablecoins on Bitcoin Returns: An Empirical Analysis Based on VAR Model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
