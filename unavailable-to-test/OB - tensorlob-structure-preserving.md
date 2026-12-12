# OB - tensorlob-structure-preserving (2026)

Paper: https://arxiv.org/html/2611.02866v1

Prompt: Build a TensorLOB classifier preserving time, side, level and attribute modes of licensed L2/L3 depth to forecast mid-price moves, benchmarking against DeepLOB net of costs. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
