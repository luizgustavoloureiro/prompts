# OB - measurement-forecasting-stock-market-volatility-literature-review-2016 (2026)

Paper: https://doi.org/10.3390/jrfm19090740

Paper claim (abstract/summary, unproven until replicated): Stock market volatility forecasting is important for risk management, portfolio allocation, and investment decision-making. This study provides a bibliometric and methodological review of stock market volatility measurement and forecasting research published between 2016 and 2025. A model-neutral search of the Web of Science Core Collection, conducted on 18 August 2026, identified 440 records. Following title, abstract, full-text, and document-type screening, 177 eligible journal articles were retained. To assess search-term sensitivity, a supplementary search conducted on 4 September 2026 using alternative volatility terminology identified 33 additional eligible studies, yielding a final corpus of 210 studies. Bibliometrix/Biblioshiny and structured methodological classification were used to examine the field. Econometric approaches remained dominant (168 studies; 80.0%), followed by Ma

Prompt: Build and evaluate 'Measurement and Forecasting of Stock Market Volatility: Literature Review (2016–2025)' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
