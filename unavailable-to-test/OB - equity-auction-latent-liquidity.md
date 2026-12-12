# OB - equity-auction-latent-liquidity (2024)

Paper: https://arxiv.org/html/2401.06724v1

Prompt: Model closing-auction order submission, cancellation and indicative-price dynamics with latent-liquidity framework and test exploitable auction imbalance. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
