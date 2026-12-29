# PD - impact-covid-19-pandemic-global-stock-market-volatility (2025)

Paper: https://doi.org/10.1051/shsconf/202522502006

Paper claim (abstract/summary, unproven until replicated): The COVID-19 pandemic, which started in late 2019, caused unprejudiced swings in the global stock markets that showed in a turbulent economy and financial system. This research expands the investigation to the main stock indices, such as S&P 500 (U.S.), CSI 300 (China), FTSE 100 (UK), and DAX (Germany), to show their response to the pandemic-induced shocks which occurred during 2019 to 2021. Carrying out event studies and the GARCH (Generalized Autoregressive Conditional Heteroskedasticity) model, the researchers bring to light that there are significant negative abnormal returns after the occurrence of major world events. The events investigated by this approach are WHO’s declaration of a Public Health Emergency of International Concern (PHEIC) and lockdowns worldwide. The results of GARCH analysis, which also show emerging markets bearing greater volatility persistence than their devel

Prompt: Build and evaluate 'The Impact of the COVID-19 Pandemic on Global Stock Market Volatility: An Integrated Analysis Using Event Study and GARCH Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
