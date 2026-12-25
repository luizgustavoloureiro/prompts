# OB - liquidity-trading-size-coexistence-dealership-auction-markets (2000)

Paper: https://doi.org/10.1111/1468-0300.00029

Paper claim (abstract/summary, unproven until replicated): This paper analyses the co‐existence of two markets for the same shares, a quote‐driven market and an order‐driven market, as observed for example for the trading of continental shares on the London SEAQ International. The focus is on the trade‐off between the uncertain execution price faced by investors on an auction market and the implicit transaction cost represented by the spread in a dealer market. We obtain that those investors who desire to make large trades will prefer to trade with the dealer, while trades of smaller size will be carried out on the auction market. Moreover, we explicitly investigate the interrelations between the two markets showing that the pricing policy followed by a dealer depends on the conditions prevailing on the auction market. (J.E.L: G10, D40)

Prompt: Build and evaluate 'Liquidity, Trading Size, and the Co‐existence of Dealership and Auction Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
