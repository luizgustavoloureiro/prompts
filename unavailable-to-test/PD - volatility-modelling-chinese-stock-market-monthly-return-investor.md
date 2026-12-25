# PD - volatility-modelling-chinese-stock-market-monthly-return-investor (2020)

Paper: https://doi.org/10.46281/ijafr.v5i1.635

Paper claim (abstract/summary, unproven until replicated): This article examines the linkage and volatility spillover among Chinese Stock Market Monthly Return and Investor Sentiment, investigating the effect dynamic links of various investor sentiment indicators and Chinese stock market return volatility. Employing the DCC and BEKK GARCH, we find investor sentiment is to some extent linked to the yield fluctuations of the Chinese stock market, but the volatility spillover is relatively weak. In the test period (2005-2020), we observe that several indicators do not explain their linkage effects with CSI 300 index of return fluctuations and volatility spillovers well, with no indicators can reflect both of these effects. Most indicators are linkage with the CSI 300 index, especially consumer confidence index (CCI), new investor account openings last month (NIA) and the volume of transactions last month (TURN) have significant linkage effects with

Prompt: Build and evaluate 'Volatility Modelling of Chinese Stock Market Monthly Return and Investor Sentiment Using Multivariate GARCH Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
