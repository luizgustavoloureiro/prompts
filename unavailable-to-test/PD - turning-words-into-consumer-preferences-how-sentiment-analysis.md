# PD - turning-words-into-consumer-preferences-how-sentiment-analysis (2018)

Paper: https://doi.org/10.1177/2056305118797724

Paper claim (abstract/summary, unproven until replicated): Sentiment analysis is an increasingly popular instrument for the analysis of social media discourse. Sentiment scores seemingly represent an objective means of assessing the mood of social media users, consumers, and the public at large. Similar to other computational tools, sentiment analysis promises to reduce complexity and mitigate information overload, and to inform the decisions of marketers, pollsters, and scholars with reliable data. This article argues that the assumptions encoded into sentiment analysis as a method are accompanied by a number of constraints, both regarding its technical limitations (in terms of what sentiment analysis can and cannot accomplish) and conceptually (in terms of what the notion of sentiment implicitly represents), constraints which are often de-emphasized in public discourse. After providing an overview of its history and development in computer sci

Prompt: Build and evaluate 'Turning Words Into Consumer Preferences: How Sentiment Analysis Is Framed in Research and the News Media' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
