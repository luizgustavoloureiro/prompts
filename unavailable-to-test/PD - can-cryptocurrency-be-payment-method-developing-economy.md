# PD - can-cryptocurrency-be-payment-method-developing-economy (2023)

Paper: https://doi.org/10.4018/jeco.320223

Paper claim (abstract/summary, unproven until replicated): This study sought to understand the factors driving the consumer adoption of a cryptocurrency, in particular Bitcoin, as an electronic payment (e-payment) system for electronic commerce (e-commerce) transactions within a developing economy such as South Africa. The advent of e-commerce has led to increased online transactions facilitated by e-payment systems, which can fall prey to opportunistic hackers. Cryptocurrencies have been pegged as a solution to this security issue. However, little is currently known around consumer propensity to use a cryptocurrency as an e-payment option, particularly within a developing economy. The investigated factors that could influence user adoption were based on literature and tested on a South African representative sample of 814 respondents. Of the factors identified from literature, the study found that “perceived usefulness and perceived ease of use

Prompt: Build and evaluate 'Can Cryptocurrency Be a Payment Method in a Developing Economy?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
