# PD - readability-10-k-reports-insider-trading-profitability (2021)

Paper: https://doi.org/10.1177/03128962211025118

Paper claim (abstract/summary, unproven until replicated): This study links the readability of 10-K reports to insider trading profitability. Using a sample of 102,060 insider transactions in the United States between 1994 and 2016, we empirically demonstrate that less readable 10-K reports increase profitability from insider trading. Consistent with the proprietary cost argument, we also document that readability impacts on insider trading profitability are more pronounced for research and development–intensive firms, for firms facing higher product market competition and trade secrecy, and for firms with lower levels of voluntary management disclosures. Overall, this study supports the proprietary cost and strategic information asymmetry channel of readability and suggests that less readable reports lead to the exploitation of information advantages by insiders. JEL Classification: D4, G14, G34, G40

Prompt: Build and evaluate 'The readability of 10 - K reports and insider trading profitability' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
