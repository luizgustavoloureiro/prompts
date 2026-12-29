# PD - impact-covid-19-pandemic-news-cryptocurrency-market-gold (2022)

Paper: https://doi.org/10.3390/econometrics10020026

Paper claim (abstract/summary, unproven until replicated): In this paper, we investigate the relationship between the RavenPack news-based index associated with coronavirus outbreak (Panic, Sentiment, Infodemic, and Media Coverage) and returns of two commodities—Bitcoin and gold. We utilized the novel quantile-on-quantile approach to uncover the dependence between the news-based index associated with coronavirus outbreak and Bitcoin and gold returns. Our results reveal that the daily levels of positive and negative shocks in indices induced by pandemic news asymmetrically affect the Bearish and Bullish on Bitcoin and gold, and fear sentiment induced by coronavirus-related news plays a major role in driving the values of Bitcoin and gold more than other indices. We find that both commodities, Bitcoin and gold, can serve as a hedge against pandemic-related news. In general, the COVID-19 pandemic-related news encourages people to invest in gold and

Prompt: Build and evaluate 'Impact of COVID-19 Pandemic News on the Cryptocurrency Market and Gold Returns: A Quantile-on-Quantile Regression Analysis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
