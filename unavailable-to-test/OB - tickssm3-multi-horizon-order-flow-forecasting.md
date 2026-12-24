# OB - tickssm3-multi-horizon-order-flow-forecasting (2026)

Paper: TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans (arXiv:2612.26164, announced 17 Dec 2026)
https://arxiv.org/abs/2612.26164

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract)
3.54M-param continuous-time model forecasting realized vol, trade count, returns, order-flow imbalance, jump prob 5s-15min; zero-shot BTC/ETH transfer led OFI at several horizons; frozen representation beat v2 on 19/20 probe targets.

## Exact rules to implement
Needs tick/order-flow (trade + book) data - unavailable. If licensed depth obtained via Reuters/LSEG Real-Time SDK (https://github.com/Refinitiv/Real-Time-SDK; SDK open source, feed needs entitlement): universe BTC/ETH + liquid equities, horizons {5s,15s,60s,5m,15m}, signal = forecast OFI/return, entry next tick/bar, exit at horizon, sizing proportional to forecast edge capped by participation {1,5}% ADV, latency budget stated and measured. Never simulate depth and present as LSEG data.
- Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options: state bps and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Fixed rules, next-bar fills, adjusted prices, no look-ahead (signal uses only data <= t), frozen parameters/seeds, unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / HRP as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, average/max exposure, trades count, gross vs net of costs/slippage/financing.

## Validation
In-sample vs out-of-sample split stated before running; walk-forward (rolling train, next-period apply); parameter sensitivity over the full grid above (headline cell must not be an isolated spike - correct for multiple testing); regime breakdown (2020 COVID, 2022 bear, 2023-2026, high/low vol); placebo/shuffled-signal control.

## Outputs
Equity curve and drawdown series (data + chart), net of costs; trade/rebalance log.

## Verdict and kill criteria
Compare replicated net result against the paper claim above and explain the gap (data, timing, costs, retrospective parameter selection, leverage/caps). Kill criteria stated before running: kill if walk-forward net Sharpe <= benchmark; kill if edge vanishes at 10 bps costs; kill if only the retrospectively best parameter cell works; kill if drawdown exceeds benchmark with no compensating return. Claims unproven until replicated after costs.
