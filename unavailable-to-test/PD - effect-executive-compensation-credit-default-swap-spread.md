# PD - effect-executive-compensation-credit-default-swap-spread (2019)

Paper: https://doi.org/10.22146/gamaijb.32246

Paper claim (abstract/summary, unproven until replicated): Investors have been trying to formulate the optimum composition of executives’ compensation which will incentivize the executives to perform better and act in the shareholders’ best interests. This study aims to find empirical evidence about the impact of executive compensation on the default risk with the Credit Default Swap (CDS) spread as the proxy, using panel data to test the research model, which combines the analysis of cross-section and time series data. The study is conducted based on 1,416 observations of 177 U.S. companies from 2008-2015. The data are mainly collected from Datastream, Compustat, CRSP, and the US SEC’s EDGAR database. The current study provides a contribution by suggesting that executives’ compensation will trigger risk-taking behavior. The results of this study reveal, firstly, both equity-based compensation and debt-like compensation induce risk-taking behavi

Prompt: Build and evaluate 'The Effect of Executive Compensation on Credit Default Swap Spread' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
