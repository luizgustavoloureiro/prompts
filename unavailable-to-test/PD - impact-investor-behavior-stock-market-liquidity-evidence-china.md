# PD - impact-investor-behavior-stock-market-liquidity-evidence-china (2019)

Paper: https://doi.org/10.3390/e21111111

Paper claim (abstract/summary, unproven until replicated): Investor behavior is one of the important factors that affects market liquidity. It is very interesting to find out how investor behavior affects stock market liquidity. The Investor sentiment changes and information cognitive ability affect not only their expected returns but also market liquidity through short-selling restrained market behavior. This paper gives a comprehensive index of investor sentiment based on the entropy method. According to the empirical analysis based on evidence from China, we obtain the following results: The investor sentiment has a positive impact on market liquidity; the development of margin trading has curbed the positive impact of investor sentiment on market liquidity; the information cognitive ability has a negative impact on market liquidity; the explosive information volume enhances the market liquidity in the bull, weakens the market liquidity in th

Prompt: Build and evaluate 'Impact of Investor Behavior and Stock Market Liquidity: Evidence from China' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
