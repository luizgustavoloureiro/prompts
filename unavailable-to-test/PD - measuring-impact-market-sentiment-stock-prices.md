# PD - measuring-impact-market-sentiment-stock-prices (2024)

Paper: https://doi.org/10.38124/ijisrt/ijisrt24oct601

Paper claim (abstract/summary, unproven until replicated): This study considers the impact of investor sentiment on stock market prices, it is when something beyond traditional economic factors, such as emotions or perceptions that play dominating role in driving psychological and real pricing. This behaviour in investor sentiment often leads to irrational decision making, always influenced by news, social media and the movements of markets. This will make stocks price more volatile. Through sentiment analysis, historical stock data and behavioural finance models the study examines times when there were significant movements in the market. These trends suggest that happy days can cause major prices to rise (along with the sun) and bad news can punch holes in a report even if business hasn't really looked any worse. The regulators and the investors should understand that sentiment can improve the efficiency of the stock price-prediction algorithm

Prompt: Build and evaluate 'Measuring Impact of Market Sentiment on Stock Prices' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
