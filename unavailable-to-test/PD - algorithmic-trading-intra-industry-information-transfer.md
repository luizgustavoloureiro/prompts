# PD - algorithmic-trading-intra-industry-information-transfer (2026)

Paper: https://doi.org/10.1007/s11142-026-09954-3

Paper claim (abstract/summary, unproven until replicated): We examine the role of algorithmic trading in transmitting intra-industry information. Using a comprehensive U.S. sample, we find that algorithmic trading amplifies the stock price reactions of non-announcing firms to the earnings announcements of industry peers that report earlier in the same fiscal quarter. Further analyses reveal that sector exchange-traded funds serve as an important channel through which algorithmic trading facilitates the diffusion of industry information. Moreover, the effect of algorithmic trading strengthens when peers’ information is more relevant to the focal firm and of higher reporting quality. Finally, our evidence suggests that these effects reflect enhanced price discovery rather than temporary overreaction. Overall, our findings illuminate the informational role of algorithmic trading and its implications for market efficiency.

Prompt: Build and evaluate 'Algorithmic trading and intra-industry information transfer' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
