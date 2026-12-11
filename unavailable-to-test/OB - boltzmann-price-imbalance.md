# OB - boltzmann-price-imbalance (2025)

Paper: https://arxiv.org/pdf/2507.09734

Prompt: Build a maximum-entropy Boltzmann fair-price estimator from top-of-book volume imbalance, compare with mid/weighted-mid/microprice, and test drift/volatility implications out of sample. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
