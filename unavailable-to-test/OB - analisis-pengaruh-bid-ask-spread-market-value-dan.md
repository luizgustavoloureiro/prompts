# OB - analisis-pengaruh-bid-ask-spread-market-value-dan (2021)

Paper: https://doi.org/10.36257/jamb.v2i1.3820

Paper claim (abstract/summary, unproven until replicated): This study aims to determine and prove the effect of bid-ask spread, market value, and earnings per share on the holding period of LQ45 company shares on the Indonesia Stock Exchange. The population in this study were companies listed on the LQ45 Index from 2017 to 2019. A sample of 30 companies with a total of 90 data was determined by purposive sampling technique. The analysis technique used in this research is multiple linear regression. The data used in this study are closing price, number of outstanding shares, stock trading volume, and bid and ask prices. The results of the Adjusted R2 study indicate that holding period variations can be explained by three variables, namely bid-ask spread, market value and earnings per share. The results of the t test show that the bid-ask spread variable has a positive and significant effect on the holding period, market value has a negative and i

Prompt: Build and evaluate 'Analisis Pengaruh Bid Ask Spread, Market Value dan Earning Per Share Terhadap Holding Period Saham Perusahaan LQ45 di Bursa Efek Indonesia' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
