# PD - hedging-safe-haven-diversification-roles-different-cryptocurrencies-go (2025)

Paper: https://doi.org/10.1108/jrf-02-2025-0098

Paper claim (abstract/summary, unproven until replicated): Purpose This study aims to examine how cryptocurrency returns – specifically Bitcoin, Cardano and Tether – respond to unexpected shocks in inflation and interest rates and assess their potential as hedge, safe-haven or diversifier assets against them, comparing them to gold, the traditional safe-haven asset. Design/methodology/approach The research spans two sub-periods (2019–2021 with stable interest rates and 2022–2024 with rising rates) and uses quantile regression to capture the distribution of returns across market conditions. Findings The main findings of this study reveal that, first, Tether shows a consistently negative and statistically significant relationship with both nominal and real interest rates during bull markets, evidencing Tether’s role as a hedge asset against interest rates. Second, Tether together with Cardano throughout the full period and the second sub-period of

Prompt: Build and evaluate 'Hedging, safe-haven and diversification roles of different cryptocurrencies and gold under inflationary pressures' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
