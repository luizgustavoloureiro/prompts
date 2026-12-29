# PD - profitability-liquidity-firm-size-dividend-payout-ratio-moderating (2022)

Paper: https://doi.org/10.47191/ijmra/v5-i7-33

Paper claim (abstract/summary, unproven until replicated): The dividend payout ratio determines the investment decisions made by investors and determines the company's financial condition. Generally, investors prefer companies with high and relatively stable profit sharing as a signal for the prospect of the company's performance in the future. Dividend distribution is based on the company's dividend policy. Not all companies distribute dividends because dividend distribution by the company will reduce the amount of retained earnings thereby reducing the number of the company's internal sources of funds even though the company earns high profits. Several studies on the factors that affect the dividend payout ratio give different results. This study aims to measure the effect of profitability, liquidity, firm size, and leverage on the dividend payout ratio. This research was conducted on primary consumer goods sector companies listed on the Indon

Prompt: Build and evaluate 'Profitability, Liquidity, Firm Size, Dividend Payout Ratio and Moderating Effect of Leverage' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
