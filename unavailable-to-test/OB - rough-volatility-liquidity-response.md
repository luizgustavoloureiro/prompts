# OB - rough-volatility-liquidity-response (2026)

Paper: Rough Volatility as an Effective Liquidity Response (SSRN abstract_id=7815878, posted 24 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7815878

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Fractional Volterra kernel derived as effective response of latent-liquidity system: reaction-diffusion order book linearisation gives damped Abel susceptibility for local liquidity slope; slope has fractional Brownian tangent H=d in ideal limit; predicts where fractional approximation must fail.

## Exact rules to implement
Order-book/tick paper: needs licensed depth/trade data - reference licensed Reuters/LSEG depth via the LSEG Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement); never simulate depth and claim it is that feed. Validation needs licensed depth to measure local liquidity slope/replenishment. Simulation may check math only, never presented as feed replication.

- Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Fixed rules, next-bar fills, adjusted prices, no look-ahead (signal uses only data <= t), frozen parameters/seeds, unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, average/max exposure, trades count, gross vs net of costs/slippage/financing.

## Validation
In-sample vs out-of-sample split stated before running; walk-forward (rolling train, next-period apply); parameter sensitivity over the full grid above (headline cell must not be an isolated spike - correct for multiple testing); regime breakdown (2020 COVID, 2022 bear, 2023-2026, high/low vol); placebo/shuffled-signal control.

## Outputs
Equity curve and drawdown series (data + chart), net of costs; trade/rebalance log.

## Verdict and kill criteria
Compare replicated net result against the paper claim above and explain the gap (data, timing, costs, retrospective parameter selection, leverage/caps). Kill criteria stated before running: kill if walk-forward net Sharpe <= benchmark; kill if edge vanishes at 10 bps costs; kill if only the retrospectively best parameter cell works; kill if drawdown exceeds benchmark with no compensating return. Claims unproven until replicated after costs.
