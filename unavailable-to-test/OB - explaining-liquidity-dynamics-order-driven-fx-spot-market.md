# OB - explaining-liquidity-dynamics-order-driven-fx-spot-market (2014)

Paper: https://doi.org/10.59139/ps.2014.03.1

Paper claim (abstract/summary, unproven until replicated): The paper investigates the dynamics of several intraday liquidity measures for the Reuters Dealing 3000 Spot Matching System that constitutes a major order driven interbank spot market for the EUR/ PLN. We derive the time-of-day and the day-of-week effects for different liquidity variables representing the shape of the limit order book. In order to capture the strong persistence exhibited by liquidity, the long memory Autoregressive Conditional Duration (ACD) models are applied. Special attention is paid to the impact of information arrival on liquidity fluctuations. We document the signifi cant positive impact of probability of informed trading (PIN) on the price impact of trading and the bid-ask spread and the negative impact of the PIN on the liquidity supply on the ask side of the market (orders to sell euro), after controlling for the effects of other covariates such as the trading 

Prompt: Build and evaluate 'Explaining Liquidity Dynamics in the Order Driven FX Spot Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
