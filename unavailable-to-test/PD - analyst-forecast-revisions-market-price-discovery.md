# PD - analyst-forecast-revisions-market-price-discovery (2003)

Paper: https://doi.org/10.2308/accr.2003.78.1.193

Paper claim (abstract/summary, unproven until replicated): We document several factors that help explain cross-sectional variations in the post-revision price drift associated with analyst forecast revisions. First, the market does not make a sufficient distinction between revisions that provide new information (“high-innovation” revisions) and revisions that merely move toward the consensus (“low-innovation” revisions). Second, the price adjustment process is faster and more complete for “celebrity” analysts (Institutional Investor All-Stars) than for more obscure yet highly accurate analysts (Wall Street Journal Earnings-Estimators). Third, controlling for other factors, the price adjustment process is faster and more complete for firms with greater analyst coverage. Finally, a substantial portion of the delayed price adjustment occurs around subsequent earnings-announcement and forecast-revision dates. Collectively, these findings show that m

Prompt: Build and evaluate 'Analyst Forecast Revisions and Market Price Discovery' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
