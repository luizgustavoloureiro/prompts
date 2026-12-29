# PD - relationship-between-asian-credit-default-swap-equity-markets (2009)

Paper: https://doi.org/10.1108/15587890980000414

Paper claim (abstract/summary, unproven until replicated): When extended to sovereign issuers, the Merton‐type structural model suggests a negative relationship between sovereign credit default swap (CDS) spreads and stock prices. In practice, capital structure arbitrage that exploits such relationships should foster the integration of CDS and the stock market and improve price discovery. This paper studies the dynamic relationship between sovereign CDS spreads and stock prices for seven Asian countries for the period from January 2001 to February 2007. We find a strong negative correlation between the CDS spread and the stock index for most Asian countries. A long‐run equilibrium price relationship is found for China, Korea, and Thailand. The limited integration in other countries may arise from market frictions and model applicability. In terms of price discovery, CDS markets play a leading role in five out of seven countries. Therefore, equit

Prompt: Build and evaluate 'On the Relationship Between Asian Credit Default Swap and Equity Markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
