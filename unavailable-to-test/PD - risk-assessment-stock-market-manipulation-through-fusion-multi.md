# PD - risk-assessment-stock-market-manipulation-through-fusion-multi (2026)

Paper: https://doi.org/10.1371/journal.pone.0343442

Paper claim (abstract/summary, unproven until replicated): Against the backdrop of increasingly diversified and concealed forms of stock market manipulation, approaches based solely on trading data or financial indicators face growing limitations in complex and information-intensive market environments. To assess stock market manipulation risk, this study constructs a firm–month level multi-source panel dataset by retrospectively labeling violation periods at the monthly frequency based on manipulation cases sanctioned by the CSRC (China Securities Regulatory Commission). The dataset integrates corporate disclosures, investor sentiment derived from online public opinion, and market trading characteristics. A supervised learning framework that fuses textual representations and numerical features is then employed to generate manipulation risk probabilities, supporting risk ranking and tiered screening in regulatory applications. Empirical results 

Prompt: Build and evaluate 'Risk assessment of stock market manipulation through the fusion of multi-source textual and trading data: Evidence from China’s A-share market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
