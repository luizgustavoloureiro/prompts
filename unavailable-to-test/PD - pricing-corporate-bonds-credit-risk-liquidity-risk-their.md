# PD - pricing-corporate-bonds-credit-risk-liquidity-risk-their (2021)

Paper: https://doi.org/10.1155/2021/6681035

Paper claim (abstract/summary, unproven until replicated): This paper proposes a generalized bond pricing model, accounting for all the effects of credit risk, liquidity risk, and their correlation. We use an informed trading model to specify the bond liquidity payoff and analyze the sources of liquidity risk. We show that liquidity risk arises from reduced information accuracy and market risk tolerance, and it is market risk tolerance that links credit and liquidity. Then, we extend the traditional bond pricing model with only credit risk by incorporating liquidity risk into the framework in which the probabilities of the two risk events are estimated by a joint distribution. Using numerical examples, we analyze the role of the correlation between credit and liquidity in bond pricing, especially during a financial crisis. We document that the varying correlation between default and illiquidity explains the phenomenon of bond death spiral observ

Prompt: Build and evaluate 'Pricing Corporate Bonds with Credit Risk, Liquidity Risk, and Their Correlation' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
