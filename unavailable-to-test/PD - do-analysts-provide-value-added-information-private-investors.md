# PD - do-analysts-provide-value-added-information-private-investors (2005)

Paper: https://doi.org/10.24122/tve.a.2005.3.1.4

Paper claim (abstract/summary, unproven until replicated): The study analysed the price behaviour of stocks recorded under Børsens Aktiepanel in the Danish business magazine Børsen. These stocks make up the components of the KFXindex, which serves as the main index for the Danish stock market. No significant abnormal return was observed during the 6?day event period when either a new ?strong buy? or a new ?sell? recommendation was published. Significant positive abnormal returns were noticed in the post?sell recommendation period. At the same time the KFX index yielded a positive return. This means that analysts´ recommendations concerning the observed stocks surrounding the event day did not seem to offer any value to investors. ?Sell? recommendations served as contrarian signals in the long term. ?Buy? recommendations never offered any value in excess of market index return. According to the results of this study, analysts on the Danish market

Prompt: Build and evaluate 'Do Analysts Provide Value?Added Information to Private Investors? ? An Event Study On Analysts´ Recommendations concerning the Danish Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
