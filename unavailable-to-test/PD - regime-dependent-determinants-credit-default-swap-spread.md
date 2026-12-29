# PD - regime-dependent-determinants-credit-default-swap-spread (2012)

Paper: https://doi.org/10.1108/jdqs-01-2012-b0002

Paper claim (abstract/summary, unproven until replicated): This study investigates the influence of theoretical determinants on the Korea sovereign CDS spreads from January 2007 to September 2009 based on structural credit risk model. For the analysis of determinants on the sovereign CDS spread, this study adopts interest swap rate as reference interest rate, and decomposes yields curve into two components, ie, interest level and slope. Considering multivariate regression in level and difference variables, Stock returns and Interest rates have a significant effect on the CDS spreads among the theoretical determinants of structural credit risk models. CDS spreads may behave quite differently during volatile regime compared with their behavior in tranquil regime. We therefore apply Markov switching model to investigate the possibility that the influence of theoretical determinants of CDS spread has a regime dependent behavior. In all regimes Korea

Prompt: Build and evaluate 'Regime Dependent Determinants of Credit Default Swap Spread' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
