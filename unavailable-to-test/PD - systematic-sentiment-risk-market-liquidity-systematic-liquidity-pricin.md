# PD - systematic-sentiment-risk-market-liquidity-systematic-liquidity-pricin (2025)

Paper: https://doi.org/10.58567/jea04020002

Paper claim (abstract/summary, unproven until replicated): Investors are keenly interested in the risk of informed trading, as it can have an immediate impact on transaction costs imposed by liquidity providers. This paper examines microblogging-based informed trading as a systematic risk for liquidity at both market and firm levels. Assets at firm level were categorized into financial and non-financial perspective. In this context, the study constructed a bank index and non-financial firms (NFF) index within the broader market. In a relative market, the liquidity was priced pessimistically and a higher probability for appearance of spread was noted during pessimism environments. The bank index liquidity was significantly responsive towards systematic bearish and bullish sentiments. In addition, the posterior probability of systematic sentiment risk was considerably higher for bank assets’ liquidity. The NFF index liquidity was not exposed to th

Prompt: Build and evaluate 'Systematic Sentiment Risk & Market Liquidity: Systematic Liquidity Pricing in Light of the Microblogging Content' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
