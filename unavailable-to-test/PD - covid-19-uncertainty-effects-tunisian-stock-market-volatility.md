# PD - covid-19-uncertainty-effects-tunisian-stock-market-volatility (2024)

Paper: https://doi.org/10.3390/jrfm17090403

Paper claim (abstract/summary, unproven until replicated): This study rigorously investigates the impact of COVID-19 on Tunisian stock market volatility. The investigation spans from January 2020 to December 2022, employing a GJR-GARCH model, bias-corrected wavelet analysis, and an ARDL approach. Specific variables related to health measures and government interventions are incorporated. The findings highlight that confirmed and death cases contribute significantly to the escalation in TUNINDEX volatility when using both the conditional variance and the realized volatility. Interestingly, aggregate indices related to government interventions exhibit substantial impacts on the realized volatility, indicating a relative resilience of the Tunisian stock market amidst the challenges posed by COVID-19. However, the application of the bias-corrected wavelet analysis yields more subtle outcomes in terms of the correlations of both measures of volatilit

Prompt: Build and evaluate 'COVID-19 and Uncertainty Effects on Tunisian Stock Market Volatility: Insights from GJR-GARCH, Wavelet Coherence, and ARDL' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
