# PD - analisis-perbandingan-average-abnormal-return-dan-average-trading (2019)

Paper: https://doi.org/10.24815/jimeka.v4i4.15231

Paper claim (abstract/summary, unproven until replicated): This study aims to analyzed the diffirences in average abnormal pengmbalians and average trade volume activity before and after the 2019 legislative and presidential election.The result shows that: (1) Base on the results of the test of the average abnormal pengmbalian while the event periode, the average abnormal pengmbalian before and after the 2019 legislative and presidential election. (2) From the results of the test of the average trading volume activity before and after 2019 legislative and presidential election es shows that there are statistically different average trading volume activity before and after 2019 legislative and presidential election. Based on the results, the issuers are advisable to improve the fundamental quality of the company. Investors are recommended to improve their competence in interpreting information related to stock prices as good news or bad news. For

Prompt: Build and evaluate 'ANALISIS PERBANDINGAN AVERAGE ABNORMAL RETURN DAN AVERAGE TRADING VOLUME ACTIVITY SEBELUM DAN SETELAH PEMILIHAN LEGISLATIF DAN PEMILIHAN PRESIDEN TAHUN 2019' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
