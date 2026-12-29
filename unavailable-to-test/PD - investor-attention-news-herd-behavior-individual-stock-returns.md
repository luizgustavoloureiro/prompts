# PD - investor-attention-news-herd-behavior-individual-stock-returns (2023)

Paper: https://doi.org/10.58886/jfi.v21i2.6300

Paper claim (abstract/summary, unproven until replicated): Structured Abstract Purpose: This paper examines the herd behavior of individual returns around their industry average in stressful market condition, when industry-wide investor attention is high or low, and when good or bad industry-wide news reach the market. Design/Methodology: Decile portfolios are formed based on proxies of aggregate market condition, industry-wide level of investor attention and industry-wide news signal. Indicator variables identifying the months in the highest and lowest portfolios are then entered in regression tests to capture the degree to which returns herd around their industry. Both cross-sectional and absolute deviations from industry average are used to measure herding. Findings: The analysis reveals that for the majority of industries, herding exist in calm market conditions. Moreover, herding appears to be concentrated in months where the industries rec

Prompt: Build and evaluate 'Investor Attention, News and the Herd Behavior of Individual Stock Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
