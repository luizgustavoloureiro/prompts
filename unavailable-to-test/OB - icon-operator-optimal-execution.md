# OB - icon-operator-optimal-execution — Solving Optimal Execution Problems via In-Context Operator Networks (2025)

Paper: https://arxiv.org/abs/2501.15106

Prompt: Build ICON-OCnet to infer transient propagator impact from in-context examples and recover the execution policy, testing misspecified impact kernels. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
