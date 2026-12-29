# PD - beyond-noise-quantifying-impact-social-media-sentiment-volume (2025)

Paper: https://doi.org/10.57233/gujoba.v4i2.40

Paper claim (abstract/summary, unproven until replicated): The rapid diffusion of social media has fundamentally altered the landscape of financial information dissemination, with important implications for market stability, particularly in emerging economies. This study investigates the extent to which multidimensional social media dynamics—sentiment polarity, message volume, and sentiment dispersion—influence stock market volatility in Nigeria. Using daily data spanning January 2020 to December 2023, we construct novel social media indicators from finance-related Twitter (X) discourse and integrate them into an Exponential GARCH (EGARCH-X) framework applied to returns on the Nigerian Exchange All-Share Index. The results reveal strong volatility persistence and a pronounced leverage effect in the Nigerian stock market. While aggregate net sentiment does not exert a statistically significant impact on volatility, both social media volume and se

Prompt: Build and evaluate 'BEYOND THE NOISE: QUANTIFYING THE IMPACT OF SOCIAL MEDIA SENTIMENT, VOLUME, AND DISPERSION ON STOCK MARKET VOLATILITY IN NIGERIA' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
