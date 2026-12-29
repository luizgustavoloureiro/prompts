# PD - spillover-effects-cryptocurrency-trading-ban-social-media-domestic (2025)

Paper: https://doi.org/10.54254/2754-1169/2025.20391

Paper claim (abstract/summary, unproven until replicated): In 2021, China implemented a sweeping cryptocurrency trading ban, significantly disrupting the cryptocurrency market. However, the impact of this regulatory action on domestic fintech companies has largely been overlooked. This paper investigates two key research questions: first, whether the 2021 Chinese cryptocurrency trading ban had spillover effects on the domestic fintech sector, and second, whether crypto-related social media sentiment influenced fintech companies differently before and after the ban. To address these questions, we employ a GARCH(1,1) model to analyze market volatility and trends. Additionally, we train a fine-tuned BERT model to enhance the accuracy of social media sentiment analysis. Our findings reveal that the cryptocurrency ban not only directly impacted the crypto market but also led to significant negative spillover effects on fintech firms. Following the ba

Prompt: Build and evaluate 'The Spillover Effects of Cryptocurrency Trading Ban and Social Media on Domestic Fintech' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
