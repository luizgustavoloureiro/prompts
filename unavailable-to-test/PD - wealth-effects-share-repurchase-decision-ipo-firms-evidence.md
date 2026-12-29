# PD - wealth-effects-share-repurchase-decision-ipo-firms-evidence (2023)

Paper: https://doi.org/10.1177/09721509231184571

Paper claim (abstract/summary, unproven until replicated): The present study shades light on the short-term wealth effects of the share repurchase decision of Indian IPO firms on their stock prices. For the years 2000–2019, the sample considers the IPO companies who announce buybacks within 5 years after their listing. By evaluating short-term fluctuations in stock prices around the buyback announcement date, wealth effects have been quantified using the event study approach. According to our empirical investigation, investors responded favourably to the news and produced positive 1.13% nonsignificant abnormal returns on the event day. Further investigation finds that these companies likewise endure erratic stock performance in the days that follow the announcement, with the exception of the day when they actually purchase back their shares, which produced positive and significant abnormal returns to investors of 0.92%. Also, over the event wind

Prompt: Build and evaluate 'Wealth Effects of Share Repurchase Decision of IPO Firms: Evidence from India' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
