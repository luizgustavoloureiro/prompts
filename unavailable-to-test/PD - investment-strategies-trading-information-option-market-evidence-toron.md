# PD - investment-strategies-trading-information-option-market-evidence-toron (2011)

Paper: https://doi.org/10.19030/iber.v8i12.3194

Paper claim (abstract/summary, unproven until replicated): This paper empirically investigates the relationship between equity price change and volume in order to determine the extent to which option trading affects the absolute price?volume relationship. The analysis is based on Zellner's 'Seemingly Unrelated Regression, (SUR) method shows that, on average, the trading volume of option eligible equity issues is less sensitive to price changes than the volume of equity issues without options. This result supports the hypothesis (Ross, 1976) that investors may be more inclined to turn to the option market rather than acting directly on the securities in order to carry out their different investment strategies on the stock market. A direct implication of this finding suggests that investment strategies that use both volume and price change to make inferences for investment decisions have to integrate, at least when dealing with an option eligible 

Prompt: Build and evaluate 'Investment Strategies, Trading Information And Option Market: Evidence From The Toronto Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
