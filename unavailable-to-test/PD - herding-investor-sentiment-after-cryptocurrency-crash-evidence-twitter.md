# PD - herding-investor-sentiment-after-cryptocurrency-crash-evidence-twitter (2024)

Paper: https://doi.org/10.1186/s40854-024-00663-x

Paper claim (abstract/summary, unproven until replicated): Although the 2022 cryptocurrency market crash prompted despair among investors, the rallying cry, “wagmi” (We’re all gonna make it.) emerged among cryptocurrency enthusiasts in the aftermath. Did cryptocurrency enthusiasts respond to this crash differently compared to traditional investors? Using natural language processing techniques applied to Twitter data, this study employed a difference-in-differences method to determine whether the cryptocurrency market crash had a differential effect on investor sentiment toward cryptocurrency enthusiasts relative to more traditional investors. The results indicate that the crash affected investor sentiment among cryptocurrency enthusiastic investors differently from traditional investors. In particular, cryptocurrency enthusiasts’ tweets became more neutral and, surprisingly, less negative. This result appears to be primarily driven by a delibera

Prompt: Build and evaluate 'Herding and investor sentiment after the cryptocurrency crash: evidence from Twitter and natural language processing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
