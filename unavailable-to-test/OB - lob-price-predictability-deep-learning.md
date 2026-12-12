# OB - lob-price-predictability-deep-learning (2024)

Paper: https://arxiv.org/html/2409.14157v1

Prompt: Build a DeepLOB directional/volatility classifier separating volume-imbalance signal from price-process leakage. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
