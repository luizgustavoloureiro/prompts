# OB - abides-marl-lob-equilibrium (2025)

Paper: https://arxiv.org/abs/2511.02016v1

Prompt: Build multi-agent RL LOB simulation (informed, liquidity, noise, competing market makers) to study endogenous execution/liquidity equilibrium; simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
