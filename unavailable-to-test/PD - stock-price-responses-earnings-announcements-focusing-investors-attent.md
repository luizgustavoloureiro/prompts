# PD - stock-price-responses-earnings-announcements-focusing-investors-attent (2022)

Paper: https://doi.org/10.26845/kjfs.2022.06.51.3.309

Paper claim (abstract/summary, unproven until replicated): This study analyzes the impact of investors’ attention, market sentiment, and company characteristics on stock price responses to earnings announcements, using Korean stock market data from 2003 to 2019. First, we find that stock prices respond in the same direction as unexpected earnings, and the significance of stock price response decreases as time passes in the post-event period. Specifically, value stocks respond quickly and appropriately during an event period. The prices of growth stocks tend to overreact to good news during the event period, then show a reversal effect in the post-event period, underreact to bad news during the event period and then adjust through post-earnings announcement drift(PEAD). Second, we find that the stock prices of large and small/medium-sized companies with higher investor attention respond quickly during the event period, and those of small/medium-s

Prompt: Build and evaluate 'Stock Price Responses to Earnings Announcements: Focusing on Investors’ Attention and Market Sentiment' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
