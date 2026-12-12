# OB - optimal-execution-liquidity-uncertainty (2025)

Paper: https://ideas.repec.org/p/arx/papers/2506.11813.html

Prompt: Build an execution simulator with general LOB shapes, stochastic resilience and regime-switching liquidity vs TWAP/VWAP. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
