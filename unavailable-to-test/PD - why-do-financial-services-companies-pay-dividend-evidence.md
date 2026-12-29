# PD - why-do-financial-services-companies-pay-dividend-evidence (2017)

Paper: https://doi.org/10.21511/imfi.14(3-2).2017.09

Paper claim (abstract/summary, unproven until replicated): This study identifies the dividend policy determinants of banks and other financial institutions listed on Qatar Stock Exchange (QSE) for a period from 2009 to 2015 through studying the impact on eight factors on banks’ dividends per share. Three models were adopted to investigate the determinants of the dividend policy and the factors that affect a bank’s decision to pay out dividends. The findings indicate that the previous year’s dividends per share, earnings per share, cash flow per share, firm size and return on average equity are positively related to the current year’s dividends per share, as hypothesized. The study shows that the leverage position, bank’s life cycle and growth opportunities are negatively related to the dividend payment. The study also reveals that banks and financial institutions in Qatar do a bit of “earnings smoothing” when comparing the earnings figures with 

Prompt: Build and evaluate 'Why do financial services companies pay dividend? Evidence from Qatar Stock Exchange' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
