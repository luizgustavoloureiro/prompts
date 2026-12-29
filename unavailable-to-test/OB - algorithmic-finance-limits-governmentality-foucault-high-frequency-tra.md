# OB - algorithmic-finance-limits-governmentality-foucault-high-frequency-tra (2017)

Paper: https://doi.org/10.16995/lefou.28

Paper claim (abstract/summary, unproven until replicated): In this essay I discuss algorithmic finance, specifically the use of fully automated trading, including high-frequency trading, in the light of Michel Foucault's notion of governmentality. I argue that a governmentality perspective offers a fruitful way of understanding particular aspects of high-frequency trading, such as how algorithms are designed to govern other market participants' anticipations of market dynamics. However, I also argue that, to fully understand the realm of algorithmic finance and high-frequency trading, it is important to supplement a governmentality approach with an analytical lexicon which is not primarily centred on productive forms of power. Specifically, I suggest that, according to media discourses on high-frequency trading, algorithmic finance often works in ways that are better grasped through, e.g. Elias Canetti's work on predatory power and Roger Cailloi

Prompt: Build and evaluate 'Algorithmic Finance and (Limits to) Governmentality: On Foucault and High-Frequency Trading' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
