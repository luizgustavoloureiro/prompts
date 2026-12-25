# PD - bitcoin-vix-futures-cds-triangle-hedging-international-equity (2020)

Paper: https://doi.org/10.1108/ijoem-01-2020-0065

Paper claim (abstract/summary, unproven until replicated): Purpose In this paper, our aim is to estimate the time varying correlations between Bitcoin, VIX futures and CDS indexes and to examine in what ways these assets can act as beneficial hedge and safe haven mechanisms, useful for facing, or attenuating, the major world equity markets related risks and volatilities. Design/methodology/approach Our methodology consists to model each pair equity/asset indices by bivariate symmetric and asymmetric dynamic conditional models (A) DCC to evaluate the portfolio design associated implications on both daily and weekly collected data base, with regard to the period ranging from July, 2010 to January 2018. To assess the extent to which the Bitcoin, VIX futures and sovereign CDS may stand as diversifiers, i.e. as hedging or safe haven instruments against the various stock indexes, we adopt the same method applied by Baur and Lucey (2010). Findings Empi

Prompt: Build and evaluate 'Bitcoin, VIX futures and CDS: a triangle for hedging the international equity portfolios' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
