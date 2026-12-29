# PD - relationship-between-earnings-yield-market-value-evidence-american (1988)

Paper: https://doi.org/10.1111/j.1540-6288.1988.tb00775.x

Paper claim (abstract/summary, unproven until replicated): This paper provides new evidence on the empirical anomalies known as the earnings/price (E/P) effect and the size effect in the pricing of common stock. Previous authors have arrived at contradictory conclusions regarding the existence and relative importance of the anomalies, and the intent of this paper is to help clarify the issues. An empirical method used in a previous study of these issues is replicated and applied to a new set of firms—those traded on the American Stock Exchange (AMEX). This approach assures comparability with previous results and provides a sample with different market value and E/P distributions. The results from the AMEX suggest that the size effect and the E/P effect both exist and that the size effect is predominant. These results persist even after accounting for the January effect.

Prompt: Build and evaluate 'THE RELATIONSHIP BETWEEN EARNINGS YIELD AND MARKET VALUE: EVIDENCE FROM THE AMERICAN STOCK EXCHANGE' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
