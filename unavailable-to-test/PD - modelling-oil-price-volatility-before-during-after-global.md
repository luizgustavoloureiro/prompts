# PD - modelling-oil-price-volatility-before-during-after-global (2014)

Paper: https://doi.org/10.1111/opec.12037

Paper claim (abstract/summary, unproven until replicated): In this paper, we evaluate the comparative performance of volatility models for oil price using daily returns of crude oil price. The innovations of this paper are in three folds: (i) we consider two prominent oil prices namely B rent and W est T exas I ntermediate ( WTI ); (ii) we analyse these prices across three subsamples namely periods before, during and after the global financial crisis; and (iii) we also analyse the comparative performance of both symmetric and asymmetric volatility models for these oil prices. We find inconsistent patterns in the performance of the volatility models over the subsamples. On the average, however, we find evidence of leverage effects in both oil prices and therefore, investors in the oil market react to news. Specifically, we find that bad news in the oil market increased volatility in crude oil price than good news. We also find high level of persi

Prompt: Build and evaluate 'Modelling oil price volatility before, during and after the global financial crisis' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
