# OB - spoofability-detection (2025)

Paper: https://ideas.repec.org/p/arx/papers/2504.15908.html

Prompt: Build a research detector for spoofable large limit orders using multi-scale Hawkes order-flow variables (size and distance from best prices). Detection/warning only, never trade on it automatically. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
