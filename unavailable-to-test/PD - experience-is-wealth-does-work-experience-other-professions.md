# PD - experience-is-wealth-does-work-experience-other-professions (2025)

Paper: https://doi.org/10.1177/0148558x251384349

Paper claim (abstract/summary, unproven until replicated): We document that, among stocks held in mutual fund portfolios, fund managers tend to invest more heavily in firms for which they have prior professional experience in the form of working for sell-side analysts, audit firms, and underwriters in capacities where they could learn about companies that may belong to their portfolios when they later become fund managers. Cross-sectional results reveal that the impact of this professional experience intensifies when the work experience is less distant and lasts for longer, when the firm suffers more severe agency problems and worse information asymmetry, and when the fund manager has more power. Additionally, we observe that fund managers trade on stocks of firms for which they have relevant professional experience prior to upcoming earnings news, and this trading activity leads to superior returns to their funds. Finally, we document empirical

Prompt: Build and evaluate 'Experience Is Wealth: Does Work Experience in Other Professions Matter to Mutual Fund Managers’ Portfolio Decisions?' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
