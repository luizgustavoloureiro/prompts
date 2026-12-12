# OB - fill-probabilities-state-dependent-flows (2024)

Paper: https://arxiv.org/abs/2403.02572

Prompt: Build state-dependent queueing model estimating fill probability by book level and use it to choose passive placement vs crossing the spread. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
