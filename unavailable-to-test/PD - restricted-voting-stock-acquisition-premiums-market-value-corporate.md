# PD - restricted-voting-stock-acquisition-premiums-market-value-corporate (1990)

Paper: https://doi.org/10.1111/j.1540-6288.1990.tb00791.x

Paper claim (abstract/summary, unproven until replicated): This paper examines the valuation and financial histories of 152 British firms that have two or more common share classes with differential voting rights outstanding at some time between 1955 and 1982. Over 16,000 monthly price pairs are examined, and on average, the superior voting (SV) shares market prices exceed those of the otherwise equivalent class of restricted voting (RV) shares by 13.3 percent. Liquidity factors, if anything, attenuate this result since RV shares trade much more frequently than SV shares. Forty‐three of the sample companies are acquired while they have multiple share classes outstanding, and a higher price is paid for the SV share class than for the RV share class in 37 cases. The SV share price premium is found to be positively related to insider holdings of SV shares and negatively related to insider holdings of RV shares.

Prompt: Build and evaluate 'Restricted Voting Stock, Acquisition Premiums, and the Market Value of Corporate Control' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
