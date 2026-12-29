# PD - escaping-crash-protective-power-liquidity-pakistan-stock-market (2026)

Paper: https://doi.org/10.7454/icmr.v18i1.1265

Paper claim (abstract/summary, unproven until replicated): This study investigates the effect of stock liquidity on the risk of stock price crashes, taking sample of non-financial firms listed on the Pakistan Stock Exchange, from 2009 to 2024. A two-step system GMM estimation is applied to test the hypotheses. The results reveal that greater stock liquidity significantly reduces crash risk, whereas illiquidity amplifies it. Two underlying channels explain this relationship; first, liquidity strengthens block holders’ capacity to intervene, discouraging managerial tendencies to withhold adverse information, second, liquidity enhances price informativeness, limiting managerial discretion to manipulate prices through delayed disclosure of bad news. The findings imply that liquid stocks not only improve internal governance but also contribute to market stability. These insights support regulatory measures aimed at fostering liquidity, as a means of 

Prompt: Build and evaluate 'Escaping the Crash? The Protective Power of Liquidity in the Pakistan Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
