# PD - corporate-governance-variability-stock-returns (2014)

Paper: https://doi.org/10.1108/ijmf-08-2012-0090

Paper claim (abstract/summary, unproven until replicated): Purpose – The purpose of this paper is to analyze the impact of firm-level corporate governance practices on the riskiness of a firm's stock returns. Design/methodology/approach – The authors constructed an index of governance quality incorporating best practices stipulated by regulators. The authors employed regression analysis. Findings – The empirical evidence, using an index of corporate governance, shows that well-governed New Zealand firms experience lower levels of risk, ceteris paribus. In particular, the results indicate that corporate governance aspects such as board composition, shareholder rights, and disclosure practices are associated with lower levels of risk. Research limitations/implications – A limitation of the study is that the corporate governance index constructed is somewhat arbitrary and due to limitation of data availability the authors may have excluded some fac

Prompt: Build and evaluate 'Corporate governance and the variability of stock returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
