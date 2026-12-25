# PD - sentiment-trumps-fundamentals-machine-learning-evidence-drivers-crypto (2026)

Paper: https://doi.org/10.63646/yyor9860

Paper claim (abstract/summary, unproven until replicated): Whether investor sentiment is more informative than network fundamentals for cryptocurrency returns remains an empirical question. This study evaluates that proposition using a transparent, time-ordered forecasting design for Bitcoin and Ether. Daily prices and on-chain activity are drawn from Coin Metrics community data, and the Bitcoin-oriented Crypto Fear & Greed Index is obtained from Alternative.me. The index is a composite market-mood proxy rather than a pure measure of emotion because its documented components include volatility and market momentum. Daily log returns are forecast using market-history features alone or augmented with sentiment, blockchain-activity proxies, or both. Ridge regression and histogram-based gradient boosting are specified with fixed hyperparameters. Models are developed on data from June 2018 to December 2021, assessed on 2022, and refitted through 2022 

Prompt: Build and evaluate 'Sentiment Trumps Fundamentals: Machine-Learning Evidence on the Drivers of Cryptocurrency Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
