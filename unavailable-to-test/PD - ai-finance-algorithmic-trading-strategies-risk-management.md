# PD - ai-finance-algorithmic-trading-strategies-risk-management (2024)

Paper: https://doi.org/10.29070/6c954h32

Paper claim (abstract/summary, unproven until replicated): The article discusses the increasing use of artificial intelligence (AI) in financial analysis, which is causing the sector to undergo a transformation. As a result, a modernised finance curriculum is required in order to provide aspiring analysts with the necessary abilities to operate in an AI-centric environment. This study investigates the fundamental elements that should be included in an updated curriculum and suggests possible classes that may be used to meet these requirements. The need of having a full understanding of artificial intelligence and data analysis, in addition to ethical and regulatory issues, is emphasised at this point. The experimental work achieves a harmonic balance between the traditional concepts of financial analysis and the applications of artificial intelligence, which is of the utmost relevance. The cornerstone of these new curriculums is comprised of the

Prompt: Build and evaluate 'AI in Finance: Algorithmic Trading Strategies and Risk Management' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
