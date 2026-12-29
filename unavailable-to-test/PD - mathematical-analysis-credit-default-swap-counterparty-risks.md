# PD - mathematical-analysis-credit-default-swap-counterparty-risks (2019)

Paper: https://doi.org/10.1017/s0956792519000226

Paper claim (abstract/summary, unproven until replicated): A credit default swap (CDS) is an exchange of premium payments for a compensation for the occurrence of a credit event. Counterparty risks refer to defaults of parties holding CDS contracts. In this paper we develop a valuation/pricing model for a CDS subject to counterparty risks. Using the Cox–Ingersoll–Ross (CIR) model for interest rate and first arrival times of Poisson processes with variable intensities for the occurrences of credit default and counterparty defaults, we derive a mathematical formulation and make a full theoretical investigation. In addition, we develop a full theory for the corresponding infinite horizon problem and establish its connection with the asymptotic long expiry behaviour of finite horizon problem. Furthermore, we establish a connection between two major frameworks for default times: the structure model approach and the intensity model approach. We show t

Prompt: Build and evaluate 'Mathematical analysis of a credit default swap with counterparty risks' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
