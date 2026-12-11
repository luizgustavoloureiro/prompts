# OB - lob-simulation-knn-resampling (2024)

Paper: https://arxiv.org/abs/2409.06514

Prompt: Build a limit-order-book simulator using K-nearest-neighbor resampling of historical book states to evaluate/calibrate execution strategies and market impact. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
