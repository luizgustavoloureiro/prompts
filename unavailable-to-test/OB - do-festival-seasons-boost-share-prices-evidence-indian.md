# OB - do-festival-seasons-boost-share-prices-evidence-indian (2025)

Paper: https://doi.org/10.55524/irmss.2025.1.1.1

Paper claim (abstract/summary, unproven until replicated): The purpose of this research is to determine if there are certain short-horizon market patterns for each of the festival seasons within India. The data was collected using a quasi-experimental calendar event design from January 2010 through December 2024. Trading days were divided into three categories for both the broad market and sector index: before, during and after each festival season. These three categories were then used to calculate returns, realized volatility and turnover for each category relative to their respective matched control periods of non-festival days. Results indicated an identifiable pre-festival period of lower volatility with small, statistically insignificant increases in average daily returns; however, both returns and volatility during and after the festivals decreased. These results suggest that festival seasons create a more consistent near-term risk enviro

Prompt: Build and evaluate 'Do Festival Seasons Boost Share Prices? Evidence from Indian Stock Market Trading Patterns' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
