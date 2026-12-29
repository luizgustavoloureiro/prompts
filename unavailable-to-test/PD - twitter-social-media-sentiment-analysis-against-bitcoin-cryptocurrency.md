# PD - twitter-social-media-sentiment-analysis-against-bitcoin-cryptocurrency (2022)

Paper: https://doi.org/10.20884/1.jutif.2022.3.5.289

Paper claim (abstract/summary, unproven until replicated): Cryptocurrency trends, especially Bitcoin, have gained a place in a group of people and there are even countries that already use Bitcoin as a legal transaction tool. The dynamics that occur in this Bitcoin trend make many new users. This lack of understanding of the technology can cast doubt on those who want to get started, so it is necessary to conduct sentiment analysis to increase knowledge of what Bitcoin is and how it works. This study aims to conduct a Sentiment Analysis regarding Bitcoin through Twitter social media, so that their opinion on this technology will be known. The method used is by using Tweet data that has been downloaded on the www.data.world.com website. The data is the result of using the Crawling technique, then sentiment analysis is carried out to classify a tweet into Neutral, Positive, or Negative. The results showed that from the 1998 dataset, 46.69% were cl

Prompt: Build and evaluate 'TWITTER SOCIAL MEDIA SENTIMENT ANALYSIS AGAINST BITCOIN CRYPTOCURRENCY TRENDS USING RAPIDMINER' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
