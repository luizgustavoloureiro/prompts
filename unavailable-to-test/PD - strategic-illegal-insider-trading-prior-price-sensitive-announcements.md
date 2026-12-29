# PD - strategic-illegal-insider-trading-prior-price-sensitive-announcements (2011)

Paper: https://doi.org/10.1108/13590791111147460

Paper claim (abstract/summary, unproven until replicated): Purpose Using data for actual insider trading cases prosecuted by the Securities and Exchange Commission, the paper aims to investigate whether insiders trade strategically to avoid detection. Design/methodology/approach The paper analyzes actual insider trades prior to price sensitive announcements. Findings It is found that insiders are more likely to trade on high volume days, which indicates an effort to hide their trades. Further, insider trading raises the number of days with abnormally high trading volume only slightly, again indicating that insiders are avoiding attracting attention. No evidence is found that insider trading intensity increases on the insider trading day closest to the announcement day. The hypothesis that index returns for insider trading days and non‐trading days are the same cannot be rejected, which is consistent with insiders avoiding detection. For stocks s

Prompt: Build and evaluate 'Strategic illegal insider trading prior to price sensitive announcements' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
