# PD - consumer-sentiment-stock-market-reactions-role-social-media (2026)

Paper: https://doi.org/10.52783/ijept.410

Paper claim (abstract/summary, unproven until replicated): Interpersonal behavior changes have come about as a result of introduction of digital way of conducting interpersonal communication. Social media marketing effect on investor attitudes and stock market performance in emerging markets like India have been greater than that on consumer behavior and associations. This proposed research will involve the relationship that exists between stock market performance and consumers sentiments. The research seeks to determine the role of social media marketing in the current relationship, focusing especially on India. The study aims at analyzing the effect of consumer sentiments on stock market performance using signaling theory, behavioral finance and sentiments theories. The quantitative approach will be adopted to undertake this research. Respondents, involving consumers well informed about the stock market, investors and stakeholders in stock mar

Prompt: Build and evaluate 'Consumer Sentiment and Stock Market Reactions: The Role of Social Media Marketing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
