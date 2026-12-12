# OB - optimizing-broker-performance-evaluation-through-intraday-modeling-exe (2024)

Paper: https://arxiv.org/abs/2405.18936

Prompt: Replicate 'Optimizing Broker Performance Evaluation through Intraday Modeling of Execution Cost' on entitled depth data: reconstruct the book point-in-time, model partial fills and adverse selection, stress latency and fees, and pre-commit to dropping it if net performance after costs is not positive out of sample. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
