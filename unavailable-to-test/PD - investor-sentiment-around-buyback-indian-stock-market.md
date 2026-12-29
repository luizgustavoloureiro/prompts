# PD - investor-sentiment-around-buyback-indian-stock-market (2020)

Paper: https://doi.org/10.36713/epra3452

Paper claim (abstract/summary, unproven until replicated): While Buyback helps companies to invest in themselves by reducing the number of outstanding shares in the market, it increases the investor sentiment with respect to the company as the investors expect an increased Earnings Per Share, When the Earnings Per Share increases, the market react positively and shares prices will increase. This study attempts to examine the significance of stock price behavior around the public announcement of buyback. The effect of public announcement is studied by analyzing the behavior of abnormal returns of ten companies, which made buyback announcement during the financial year 2018–19. The companies were selected from securities exchange board of India (SEBI) and National Securities Exchange (NSE) website that portrays the public announcement of all such companies. This is an event study which attempts to measure the valuation effect of a corporate event,

Prompt: Build and evaluate 'INVESTOR SENTIMENT AROUND BUYBACK IN INDIAN STOCK MARKET' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
