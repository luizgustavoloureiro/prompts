# PD - does-media-sentiment-affect-stock-prices-evidence-chinas (2022)

Paper: https://doi.org/10.3389/fpsyg.2022.1040171

Paper claim (abstract/summary, unproven until replicated): Objective This paper explores the impact of media sentiment on stock prices on the Shanghai Stock Exchange Science and Technology Innovation Board (hereinafter the STAR market) from a behavioral finance perspective. Methods We collect Baidu News coverage of STAR-listed firms as the text, and measure text sentiment using a machine learning-based text analysis technique. We then empirically examine the impact of media sentiment on STAR market stock prices from two aspects: IPO pricing efficiency and IPO first-day stock performance. Results (1) Media sentiment has no significant impact on IPO pricing efficiency, thus suggesting that institutional investors participating in such offerings are generally not affected by media sentiment. (2) Optimistic media sentiment has a positive impact on IPO first-day returns, which indicates that individual investors are more easily influenced by media se

Prompt: Build and evaluate 'Does media sentiment affect stock prices? Evidence from China’s STAR market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
