# OB - rl-limit-order-execution (2023)

Paper: https://arxiv.org/abs/2301.08688

Prompt: Build a simulator-first prototype translating a high-frequency signal into limit-order placement with reinforcement learning, benchmarked against a heuristic using the same signal. Simulation/replay only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
