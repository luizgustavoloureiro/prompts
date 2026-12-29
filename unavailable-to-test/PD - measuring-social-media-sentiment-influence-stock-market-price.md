# PD - measuring-social-media-sentiment-influence-stock-market-price (2024)

Paper: https://doi.org/10.33564/ijeast.2024.v09i06.021

Paper claim (abstract/summary, unproven until replicated): —The machine learning is become more and more popular for understanding the patterns and information in various complex applications. In this work we are utilizing the machine learning techniques for understanding the patterns of stock market price. The stock market price prediction is one of the most fluctuating in nature. That incorporates the different influencing factors which make it much dynamic to understand. Therefore in this presented work for understanding the trends of the stock market data we have use the social media data analysis techniques for more accurate data prediction. The proposed model includes the natural language processing (NLP) techniques and machine learning algorithms for first computing the orientation of the sentiments of the social media. Then the common regression method has been employed over the yahoo financial data. The financial data prediction will be

Prompt: Build and evaluate 'MEASURING THE SOCIAL MEDIA SENTIMENT INFLUENCE ON STOCK MARKET PRICE PREDICTION' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
