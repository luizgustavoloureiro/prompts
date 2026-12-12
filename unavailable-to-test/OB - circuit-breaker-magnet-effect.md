# OB - circuit-breaker-magnet-effect (2024)

Paper: https://onlinelibrary.wiley.com/doi/epdf/10.1111/jofi.13310

Prompt: Build lens flagging vol/skew/volume spikes approaching circuit-breaker thresholds. Very few trigger episodes, fragile inference. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
