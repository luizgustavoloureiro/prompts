# PD - analisis-kinerja-perusahaan-pre-seasoned-equity-offerings (2017)

Paper: https://doi.org/10.24002/kinerja.v8i2.895

Paper claim (abstract/summary, unproven until replicated): The aim of this research is to prove whether earnings management persists in prior to Seasoned Equity Offerings (SEO) at the Jakarta Stock Exchange. This research is conducted by comparing financial performances during periods before SEO of companies which execute seasoned equity offerings to those which did not. Samples for this research are companies listed in the Jakarta Stock Exchange during 1997 –2002. The hypothesis for this research is that the financial performances of companies executing SEO is higher than those companies not executing SEO. Proxy for SEO is the event of right issue. Current Ratio (CR), Debt Equity Ratio (DER), Return On Investment (ROI) ratio, Net Profit Margin (NPM) ratio, and Operating Profit Margin (OPM) ratio are used to assess financial performance. 47 companies make thesample of companies executing SEO during 1997 – 2002. For comparison, non-SEO companies 

Prompt: Build and evaluate 'ANALISIS KINERJA PERUSAHAAN PRE-SEASONED EQUITY OFFERINGS' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
