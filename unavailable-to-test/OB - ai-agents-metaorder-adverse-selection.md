# OB - ai-agents-metaorder-adverse-selection (2025)

Paper: https://arxiv.org/abs/2510.27334v1

Prompt: Simulate RL market maker adversely selecting medium-frequency meta-order execution in Hawkes LOB; use as execution-defense research, randomization/slicing tests. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
