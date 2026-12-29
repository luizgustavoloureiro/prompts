# PD - corporate-governance-risk-disclosure-stock-returns-uk-financial (2025)

Paper: https://doi.org/10.1108/jaoc-03-2024-0091

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this study is to fill a gap in the extant literature on risk disclosure by providing the first evidence on how corporate governance influences FTSE all-share financial firms to reveal risk disclosure. The paper further studies the extent to which the observed risk information affects stock returns. Design/methodology/approach Using a sample period from 2005 to 2018 for UK FTSE all-share financial firms, this paper used automated textual analysis to capture risk disclosure in the narrative sections of annual reports. This paper’s findings are based on ordinary least squares (OLS) and fixed-effects estimations. Findings Based on 1,800 firm-year observations, this study finds that UK financial firms with greater board independence, higher insider ownership and stronger audit quality are more likely to provide detailed risk disclosures in the narrative sections of thei

Prompt: Build and evaluate 'Corporate governance, risk disclosure, and stock returns in UK financial firms' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
