# PD - insider-trading-india-regulatory-enforcement (2017)

Paper: https://doi.org/10.1108/jfc-12-2015-0075

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to study the effectiveness of insider trading enforcement actions in India and international dimensions. Design/methodology/approach The research is based on the insider trading regulations and amendments made during the period 1992-2015. Findings The notable observation of the study is the dearth of insider trading conviction and the paucity of prosecution for insider trading offences in India. It is difficult to resist the conclusion that surveillance and enforcement matter more than the drafting of the relevant statutes and regulations in emerging markets. Whereas, developed countries have a better record of prosecution than emerging markets. Research limitations/implications Future research may explore the factors that hinder effective regulation and recommend new methods to increase the impact of Securities and Exchange Board of India insider tra

Prompt: Build and evaluate 'Insider trading in India – regulatory enforcement' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
