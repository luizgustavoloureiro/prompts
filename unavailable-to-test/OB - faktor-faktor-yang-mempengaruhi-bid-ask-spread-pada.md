# OB - faktor-faktor-yang-mempengaruhi-bid-ask-spread-pada (2016)

Paper: https://doi.org/10.30659/jai.4.2.85-96

Paper claim (abstract/summary, unproven until replicated): The amount of information asymmetry faced by dealers will be reflected in the spread. Dealers will try to maintain the bid-ask spreads are optimal, so the need to determine the factors that affect the bid- ask spread . This study aimed to analyze the effect of stock returns, trading volume, variants of stock returns and stock prices to bid-ask spread stock . The population in this study are manufacturing companies that publish financial statements in the period 2010-2012 . The samples with purposive sampling, to obtain the 61 companies . From the data obtained were processed and analyzed using SPSS 19 o’clock, by means of multiple linear regression analysis. Multiple linear regression analysis was preceded with the classical assumption. The results showed that the first, the stock return significant negative effect on the bid- ask spread stock. Second, the volume of stock trading is not 

Prompt: Build and evaluate 'FAKTOR-FAKTOR YANG MEMPENGARUHI BID-ASK SPREAD PADA PERUSAHAAN MANUFAKTUR' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
