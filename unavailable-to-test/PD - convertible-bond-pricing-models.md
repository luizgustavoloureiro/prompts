# PD - convertible-bond-pricing-models (2013)

Paper: https://doi.org/10.1111/joes.12016

Paper claim (abstract/summary, unproven until replicated): Convertible bonds are an important segment of the corporate bond market, with worldwide outstandings approaching US$235 billion. Simple pricing models value a convertible bond as being equivalent to a straight bond with an embedded option that enables the bond holder to convert to a specific amount of common stock. The straight bond is subject to both interest rate and credit risk, whereas the option to convert is dependent on the underlying stock price, which exposes the convertible bond holder to equity risk. The complexity of these features means that convertible bonds tend to be treated casually in major derivatives and corporate finance textbooks. This paper presents a survey of the theoretical and empirical aspects of convertible bond pricing. The limitations of these studies are highlighted to identify those areas of research that may improve the valuation process and facilitate t

Prompt: Build and evaluate 'CONVERTIBLE BOND PRICING MODELS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
