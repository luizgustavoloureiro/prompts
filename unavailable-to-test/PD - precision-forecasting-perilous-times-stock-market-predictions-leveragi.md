# PD - precision-forecasting-perilous-times-stock-market-predictions-leveragi (2024)

Paper: https://doi.org/10.1108/mf-02-2024-0128

Paper claim (abstract/summary, unproven until replicated): Purpose This study explores the complex impact of COVID-19 on India's financial sector, moving beyond simplistic public health vs. economy views. We assess market vulnerabilities and analyze how public sentiment, measured through Google Trends, can predict stock market fluctuations. We propose a novel framework using Google Trends for financial sentiment analysis, aiming to improve understanding and preparedness for future crises. Design/methodology/approach Hybrid approach leverages Google Trends as sentiment tool, market data, and momentum indicators like Rate of Change, Average Directional Index and Stochastic Oscillator, to deliver accurate, market insights for informed investment decisions during pandemic. Findings Our study reveals that the pandemic significantly impacted the Indian financial sector, highlighting its vulnerabilities. Capitalizing on this insight, we built a ground-

Prompt: Build and evaluate 'Precision forecasting in perilous times: stock market predictions leveraging google trends and momentum indicators during COVID-19' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
