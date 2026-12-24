# OB - beyond-deeplob-mid-price-prediction (2026)

Paper: Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book (arXiv:2612.31148, cross-list cs.LG/q-fin.TR, 21 Dec 2026)
https://arxiv.org/abs/2612.31148

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Three DeepLOB variants (PVSLOB price/volume/derived streams, VGLOB volatility/spread/imbalance conditioning, SAL sparse attention) on FI-2010 at 10/50/100-event horizons: PVSLOB best Macro-F1 at 100 events (92.41 vs 89.18 baseline), VGLOB largest gain at 10 events.

## Exact rules to implement
Order-book paper: needs LOB event data (FI-2010-style / licensed depth) - reference licensed Reuters/LSEG depth via the LSEG Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement); never simulate depth and claim replication. If obtained: frozen train/test split by day/stock, horizons {10,50,100} events, Macro-F1 plus tradable translation: spread-crossing costs, queue/fill model, latency, net markout - classification score alone is not a strategy result.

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
