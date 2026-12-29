# PD - financial-market-contagion-risk-transmission-across-global-economies (2026)

Paper: https://doi.org/10.71086/iaje/v13i4/iaje1333

Paper claim (abstract/summary, unproven until replicated): Financial market contagion can transmit economic and financial disturbances across countries through capital flows, investor sentiment, exchange rates, interest rates, and banking linkages. This study examines financial contagion and risk transmission across advanced, emerging, and developing economies using an integrated analytical framework based on the Financial Contagion Index (FCI), Risk Transmission Index (RTI), Market Stability Index (MSI), and Economic Stability Index (ESI). The results show clear differences in financial vulnerability across economic groups. Advanced economies recorded lower FCI and RTI values of 58 and 55, with higher MSI and ESI values of 82 and 80. Emerging economies recorded FCI of 72, RTI of 74, MSI of 68, and ESI of 65, indicating moderate vulnerability. Developing economies showed the highest vulnerability, with FCI of 84 and RTI of 86, while MSI and ESI 

Prompt: Build and evaluate 'Financial Market Contagion and Risk Transmission Across Global Economies' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
