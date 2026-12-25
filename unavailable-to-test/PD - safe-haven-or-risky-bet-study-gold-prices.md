# PD - safe-haven-or-risky-bet-study-gold-prices (2025)

Paper: https://doi.org/10.20448/economy.v12i2.7726

Paper claim (abstract/summary, unproven until replicated): The purpose of this study was to investigate whether gold served as a safe haven or a risky asset during periods of heightened volatility in the Indian stock market. Given India’s cultural and economic attachment to gold, this study explored the dynamic relationship between gold prices and stock market fluctuations, particularly during times of financial uncertainty. Using daily data from 2005 to 2023, the research employed GARCH (1,1), EGARCH (1,1), and DCC-GARCH models to analyze both the unconditional and time-varying correlations between gold returns and Nifty 50 returns. The findings revealed that gold exhibited significant safe-haven characteristics during extreme market downturns, offering protection to investors against stock market losses, with strong volatility persistence in both markets and significant leverage effects in the stock market. The DCC-GARCH model showed that gold

Prompt: Build and evaluate 'Safe haven or risky bet? A study of gold prices during Indian stock market volatility' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
