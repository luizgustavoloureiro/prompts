# OB - structural-impact-bitcoin-spot-etfs-liquidity-risk-spillovers (2026)

Paper: https://doi.org/10.61173/mpgy2h45

Paper claim (abstract/summary, unproven until replicated): The listing of Bitcoin spot exchange-traded funds (ETFs) is regarded as a milestone in the “institutionalization” process of the cryptocurrency market.There has yet to be a systematic review in academia as to whether this is a structural inflection point for liquidity and risk spilloversThe microstructure of the Bitcoin Market following the launch of Bitcoin spot ETFs (Jan 2024). Cryptocurrency market underwent significant changes. First, the Authorized Participant (AP) subscription and redemption mechanism introduced by the ETFs effectively compresses price spreads across exchanges and enhances weekend market liquidity depth.These customer quotes show the market price of Ethereum Futures. This also has the effect of concentrating liquidity on leading platforms, making it more difficult for small to mid-sized exchanges to survive. Second, by incorporating Bitcoin (BTC) into the tradition

Prompt: Build and evaluate 'The Structural Impact of Bitcoin Spot ETFs on Liquidity and Risk Spillovers in the Cryptocurrency Market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
