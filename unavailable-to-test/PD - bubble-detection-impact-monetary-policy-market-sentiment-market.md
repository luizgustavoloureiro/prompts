# PD - bubble-detection-impact-monetary-policy-market-sentiment-market (2021)

Paper: https://doi.org/10.14738/abr.98.10603

Paper claim (abstract/summary, unproven until replicated): The purpose of this study is to detect the existence of a bubble stock and analyze the impact of monetary policy, market sentiment and liquidity on the property stock index in the Indonesian capital market. The data used in this study is secondary data originating from various sources for the period 2016 – 2020 using multiple linear regressions. The bubble stock detection is done by using the ratio between the property stock price index and the consumer nutrient index. The results showed that there was an indication of a moderate bubble stock in the property stock index during the research period 2016 – 2020. The factors that impacted the property stock price index were interest rates, the rupiah exchange rate against the US dollar, market sentiment and market liquidity. The increase in interest rates, the rupiah exchange rate, and market sentiment and liquidity has an impact on the incr

Prompt: Build and evaluate 'Bubble Detection and the Impact of Monetary Policy, Market Sentiment and Market Liquidity on Property Stock Price Index in Indonesia' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
