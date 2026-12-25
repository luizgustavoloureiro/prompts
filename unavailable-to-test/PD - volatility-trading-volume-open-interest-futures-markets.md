# PD - volatility-trading-volume-open-interest-futures-markets (2016)

Paper: https://doi.org/10.1108/ijmf-04-2015-0071

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to examine the effect of trading volume and open interest on volatility of futures markets. The authors capture the size and change in speculative behaviour in futures markets by examining the role of liquidity variables (trading volume and open interest) in the behaviour of futures prices. Design/methodology/approach The sample includes daily data covering the period 1996-2014 from 36 international futures markets (including currencies, commodities, stock indices, interest rates and bonds). The authors employ a two-stage estimation methodology: first, the authors employ a E-GARCH model and consider the asymmetric response of volatility to shocks of different sign. Further, the authors consider a regression framework to examine the contemporaneous relationships between volatility, trading volume and open interest. To quantify the percentage of volatil

Prompt: Build and evaluate 'Volatility, trading volume and open interest in futures markets' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
