# OB - microprice-tsetlin (2024)

Paper: https://arxiv.org/html/2411.13594v1

Prompt: Build a fast microprice estimator correcting Stoikov-style imbalance/spread microprice with higher-rank book imbalance dynamics, and test whether it predicts future mid-price better than mid/weighted-mid after costs. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
