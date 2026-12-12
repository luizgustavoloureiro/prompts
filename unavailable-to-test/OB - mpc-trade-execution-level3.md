# OB - mpc-trade-execution-level3 (2026)

Paper: https://arxiv.org/html/2603.28898v1

Prompt: Build a model-predictive-control execution engine deviating from a TWAP/VWAP schedule via a fast QP trading off completion, market impact and opportunity cost, validated on NASDAQ Level 3 data. Skeptical: 40-50% schedule-shortfall reduction is vs spread-crossing benchmarks in simulation, not live fills. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
