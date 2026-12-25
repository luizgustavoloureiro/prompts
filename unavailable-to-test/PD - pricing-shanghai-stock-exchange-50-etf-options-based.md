# PD - pricing-shanghai-stock-exchange-50-etf-options-based (2023)

Paper: https://doi.org/10.1371/journal.pone.0288266

Paper claim (abstract/summary, unproven until replicated): On March 15, 2022, the volume of trade of the Shanghai Stock Exchange (SSE) 50 ETF option contracts and the CSI 300 ETF option contracts exceeded 10 million for the first time, of which 5,707,400 50 ETF options were traded, and SSE 50 ETF options, as the main force, has become one of the most active ETF option varieties in the world after seven years of vigorous development. The SSE 50 ETF options receive highlights in risk-free arbitrage, hedging, risk management and other aspects. In order to give full play to the function of the SSE 50 ETF options, it is necessary to conduct studies on their pricing. This paper adopts the traditional classical models for pricing European-style options, the BSM model and the volatility model, to price call options and put options of the SSE ETF, and meanwhile analyzes the volatility of the SSE 50 ETF. The empirical results suggest that (1) the volatili

Prompt: Build and evaluate 'Pricing of Shanghai stock exchange 50 ETF options based on different volatility models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
