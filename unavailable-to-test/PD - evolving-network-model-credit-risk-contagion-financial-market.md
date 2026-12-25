# PD - evolving-network-model-credit-risk-contagion-financial-market (2016)

Paper: https://doi.org/10.3846/20294913.2015.1095808

Paper claim (abstract/summary, unproven until replicated): This paper introduces an evolving network model of credit risk contagion containing the average fitness of credit risk contagion, the risk aversion sentiments, and the ability of resist risk of credit risk holders. We discuss the effects of the aforementioned factors on credit risk contagion in the financial market through a series of theoretical analysis and numerical simulations. We find that, on one hand, the infected path distribution of the network gradually increases with the increase in the average fitness of credit risk contagion and the risk aversion sentiments of nodes, but gradually decreases with the increase in the ability to resist risk of nodes. On the other hand, the average fitness of credit risk contagion and the risk aversion sentiments of nodes increase the average clustering coefficient of nodes, whereas the ability to resist risk of nodes decreases this coefficient.

Prompt: Build and evaluate 'AN EVOLVING NETWORK MODEL OF CREDIT RISK CONTAGION IN THE FINANCIAL MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
