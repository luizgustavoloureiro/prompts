# OB - pengaruh-internal-control-volatilitas-saham-dan-volume-perdagangan (2018)

Paper: https://doi.org/10.17509/jpak.v6i1.15826

Paper claim (abstract/summary, unproven until replicated): Abstract The purpose of this study is to examine the effect of internal control, stock volatility, and trading volume on bid-ask spread of companies listed in LQ45 index in the period of 2011 to 2015. Dependent variable used in this study is bid-ask spread, while independent variables used in this study are internal control, stock volatility, and trading volume. By using purposive sampling method, from 45 companies listed in LQ45 index, 16 companies are choosed as the sample in this study. The type of data used in this study is secondary data which are annual report and ICamel. Data is analyzed by statistical analysis using a multiple regression analysis. Then data is processed by statistical package for social science (SPSS) 20. The results of this study show that internal control, stock volatility, and trading volume have simultaneously effect on bid-ask spread. Internal control and st

Prompt: Build and evaluate 'Pengaruh Internal Control, Volatilitas Saham, dan Volume Perdagangan Terhadap Bid-Ask Spread Pada Perusahaan yang Terdaftar dalam Indeks LQ45 Tahun 2011-2015' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
