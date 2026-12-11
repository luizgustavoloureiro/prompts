# OB - deep-lob-forecasting (2024)

Paper: http://arxiv.org/abs/2403.09267v1

Prompt: Benchmark deep-learning limit-order-book mid-price forecasting by tick-size/microstructure, and test whether forecast accuracy becomes an actionable round-trip trading result after costs — not accuracy alone. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
