# PD - earnings-price-risk-factor-capital-asset-pricing-models (2015)

Paper: https://doi.org/10.1590/1808-057x201412060

Paper claim (abstract/summary, unproven until replicated): This article integrates the ideas from two major lines of research on cost of equity and asset pricing: multi-factor models and ex ante accounting models. The earnings/price ratio is used as a proxy for the ex ante cost of equity, in order to explain realized returns of Brazilian companies within the period from 1995 to 2013. The initial finding was that stocks with high (low) earnings/price ratios have higher (lower) risk-adjusted realized returns, already controlled by the capital asset pricing model's beta. The results show that selecting stocks based on high earnings/price ratios has led to significantly higher risk-adjusted returns in the Brazilian market, with average abnormal returns close to 1.3% per month. We design asset pricing models including an earnings/price risk factor, i.e. high earnings minus low earnings, based on the Fama and French three-factor model. We conclude tha

Prompt: Build and evaluate 'The Earnings/Price Risk Factor in Capital Asset Pricing Models' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
