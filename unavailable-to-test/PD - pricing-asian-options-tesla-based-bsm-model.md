# PD - pricing-asian-options-tesla-based-bsm-model (2023)

Paper: https://doi.org/10.54691/bcpbm.v37i.3578

Paper claim (abstract/summary, unproven until replicated): Due to the interaction of the changes in the world political situation and the influence of the global epidemic, the world economy has entered a period of instability and turmoil. This can be an opportunity for people who would like to make an investment. However, without adequate research and good preparation, they may face huge losses. Therefore, this research shows how to choose a reasonable investment approach for a particular market. To be more specific, the research topic of this paper is to show how Asian put options work well in Tesla Market, and the methods of this study include the BSM model, sensitivity analysis, and making a comparison of the Asian options with the European options. Then, the results could be seen that the Asian options will be a more affordable and less risky investment strategy for the Tesla market which is a market with high volatility. Thus, to invest in 

Prompt: Build and evaluate 'Pricing of Asian Options on Tesla Based on BSM model' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
