# OB - impact-social-media-sentiment-intraday-stock-price-volatility (2025)

Paper: https://doi.org/10.35629/8028-1405124129

Paper claim (abstract/summary, unproven until replicated): This study highlights the increasing impact of real-time digital discourse on financial markets by examining the relationship between mood on social media and intraday stock price volatility. The study investigates whether online investor sentiment may account for short-term stock price variations by utilizing sentiment analysis techniques on social media sites like Twitter and Stock Twits and combining them with highfrequency trading data. The study measures sentiment signals and correlates them with intraday price changes across a selection of U.S. stocks using both lexicon-based and machine learning (including transformer-based) sentiment models. The results show a statistically significant correlation between intraday volatility and the overall sentiment on social media, especially when market activity is high. These findings highlight the significance of information-driven and behav

Prompt: Build and evaluate 'The Impact of Social Media Sentiment on Intraday Stock Price Volatility' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
