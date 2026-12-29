# PD - disclosure-before-liquidity-securities-regulation-bank-dominated-marke (2000)

Paper: https://doi.org/10.83842/companyseclaw.a001329

Paper claim (abstract/summary, unproven until replicated): Securities regulation in Vietnam developed during the 1990s in a financial system dominated by state banks, enterprise debt negotiated with ministries, and household savings that had only emerged from inflation and cash holding. The State Securities Commission was established by government decision in 1996 to prepare a securities market, the Ho Chi Minh City Securities Trading Centre began operations in 1998 after planning decisions in 1997, and Decree No (Raz Joseph, 1979). 48/1998 on Securities and the Securities Market supplied the first general rules for public offering, listing, disclosure, trading, and supervision. The Law on Companies of 1990 had already recognised joint stock companies and shares, and equitisation of state enterprises from 1992 onward created issuers whose accounts, land use rights, and social obligations had been formed under plan accounting (Civil Code Vietnam,

Prompt: Build and evaluate 'Disclosure Before Liquidity: Securities Regulation in a Bank-Dominated Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
