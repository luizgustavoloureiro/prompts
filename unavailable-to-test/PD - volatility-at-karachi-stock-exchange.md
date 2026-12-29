# PD - volatility-at-karachi-stock-exchange (1995)

Paper: https://doi.org/10.30541/v34i4iipp.651-657

Paper claim (abstract/summary, unproven until replicated): Frequent “crashes” of the stock market reported during the year 1994 suggest that the Karachi bourse is rapidly converting into a volatile market. This cannot be viewed as a positive sign for this developing market of South Asia. Though heavy fluctuations in stock prices are not an unusual phenomena and it has been observed at almost all big and small exchanges of the world. Focusing on the reasons for such fluctuations is instructive and likely to have important policy implications. Proponents of the efficient market hypothesis argue that changes in stock prices are mainly dependent on the arrival of information regarding the expected returns from the stock. However, Fama (1965), French (1980), and French and Rolls (1986) observed that volatility is to some extent caused by trading itself. Portfolio insurance schemes also have the potential to increase volatility. Brady Commission’s Rep

Prompt: Build and evaluate 'Volatility at Karachi Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
