# OB - liquidity-spill-overs-sovereign-bond-market-intra-day (2021)

Paper: https://doi.org/10.3390/economies9010035

Paper claim (abstract/summary, unproven until replicated): The purpose of this paper is to determine the liquidity spillover effects of trades executed in European sovereign bond markets and to assess the driving factors behind the magnitude of the spill-overs between different markets. The one minute-frequency limit order-book dataset is constructed from mid-2011 until end-2017 for sovereign bonds from the six largest euro area countries. It is used for the event study and panel regression model. The event study results revealed that liquidity spill-over effects of trades exist and vary highly across different order types, direction and size of the trade, the maturity of traded bonds, and various markets. The panel regression model showed that less liquid bonds and bonds whose issuer is closer by distance to the country of the traded bond have more substantial spillover effects and, at the same time, are also more affected by trades executed in

Prompt: Build and evaluate 'Liquidity Spill-Overs in Sovereign Bond Market: An Intra-Day Study of Trade Shocks in Calm and Stressful Market Conditions' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
