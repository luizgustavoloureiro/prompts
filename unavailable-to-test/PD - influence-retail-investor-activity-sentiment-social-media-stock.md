# PD - influence-retail-investor-activity-sentiment-social-media-stock (2025)

Paper: https://doi.org/10.24843/eja.2025.v35.i07.p19

Paper claim (abstract/summary, unproven until replicated): The growing participation of retail investors in social media communities has created a pressing need to understand how their activities and sentiments influence stock market dynamics. This study aims to examine the effect of investor activity and sentiment on social media on the trading volume and price volatility of small-cap stocks. A quantitative approach was adopted by surveying 200 respondents who are active in online stock communities. The data were analyzed using multiple linear regression. The results indicate that both investor activity and sentiment are positively associated with trading volume and price volatility. The regression models explain more than half of the variation in the two dependent variables. The study concludes that social media plays a significant role as a space that shapes the behavior and investment decisions of retail investors in the digital stock market

Prompt: Build and evaluate 'The Influence of Retail Investor Activity and Sentiment on Social Media on Stock Market Dynamics in Bali' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
