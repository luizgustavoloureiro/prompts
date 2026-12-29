# PD - stock-price-crash-risk-market-corporate-control (2023)

Paper: https://doi.org/10.1111/1467-8551.12782

Paper claim (abstract/summary, unproven until replicated): Recent studies suggest that greater exposure to the market for corporate control matters for managers and shareholders since it affects firms’ ex‐post risk of experiencing a stock price crash. The findings though question the direction of the effect. In contrast, in this study, we are the first to examine the effects of firms’ ex‐ante risk of experiencing a stock price crash, a likely antecedent of which is managers’ concealment of news on aspects of the market for corporate control. We find that higher crash risk leads to greater takeover target likelihood. This relationship, which is robust to duly circumventing reverse causality, depends to a significant extent on inferior managerial quality and greater managerial discretion around financial accruals, affording richer insight into the notion that correction of managerial behaviour is a stimulus for the market for corporate control, bu

Prompt: Build and evaluate 'Stock Price Crash Risk and the Market for Corporate Control' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
