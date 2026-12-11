# OB - leveraged-etf-futures-arbitrage (2026)

Paper: https://ideas.repec.org/p/arx/papers/2603.05862.html

Prompt: Build an agent-based/simulation research model of arbitrage between leveraged ETFs and index futures during crashes, measuring depth, tightness and liquidity transfer. Simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
