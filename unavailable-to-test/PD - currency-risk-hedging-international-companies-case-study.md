# PD - currency-risk-hedging-international-companies-case-study (2025)

Paper: https://doi.org/10.54254/2754-1169/2025.22105

Paper claim (abstract/summary, unproven until replicated): This study investigates the effectiveness and innovative approaches of currency risk hedging strategies for multinational corporations through the case of The Walt Disney Company's response to Japanese yen depreciation risks. Research findings reveal significant limitations of traditional foreign exchange derivatives (forwards, futures, options) in managing long-term risks. Disney's adoption of the ECU Eurobond swap strategy emerged as a superior solution through its 10-year maturity matching, cost optimization (saving ¥105 billion in financing costs), and diversified risk dispersion. This strategy innovatively utilized composite currency instruments to hedge yen-denominated revenues against a basket of European currencies, not only locking in long-term exchange rate risks but also reducing the effective financing cost to 6.8% through U.S. tax deductions. The study demonstrates that mult

Prompt: Build and evaluate 'Currency Risk Hedging of International Companies: A Case Study' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
