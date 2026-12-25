# PD - pemilihan-portofolio-cryptocurrency-bitcoin-yearn-finance-dogecoin-bin (2023)

Paper: https://doi.org/10.46576/bn.v6i1.3249

Paper claim (abstract/summary, unproven until replicated): Cryptocurrency is a digital currency that can be used for transaction tools, using cryptography so that it is difficult to counterfeit. The crypto does not have a physical form, but can still be used as a digital asset. This study aims to determine an efficient portfolio of several cryptocurrencies by forming an Efficient Frontier Line. The efficient frontier line is formed by determining the risk and return of 6 cryptocurrencies, namely Bitcoin, Dogecoin, Yearn.finance, Binance Coin, Monero and Cardano. The technique used to select the sample is direct observation or observation of the prices of 6 cryptocurrencies for the period January-December 2021. In addition, literature studies through journals, news related to cryptocurrencies are also used. To form an efficient portfolio model, this study uses quantitative and qualitative analysis. The result of this study is that there are inves

Prompt: Build and evaluate 'PEMILIHAN PORTOFOLIO CRYPTOCURRENCY: (BITCOIN, YEARN.FINANCE, DOGECOIN, BINANCE COIN, CARDANO, DAN MONERO)' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
