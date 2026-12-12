# OB - safe-constrained-rl-cross-market-execution (2025)

Paper: https://arxiv.org/html/2510.04952v1/

Prompt: Needs licensed order-book/venue data to validate beyond ABIDES simulator; if licensed Reuters/LSEG depth unavailable stop. In simulator and replay, constrained PPO+shield vs TWAP/VWAP implementation shortfall with fees/latency; kill if compliance shield or simulator impact assumptions manufacture the edge. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
