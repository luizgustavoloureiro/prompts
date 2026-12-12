# OB - risk-sensitive-rl-options-market-maker (2026)

Paper: https://arxiv.yesdonations.com/html/2611.10956v1

Prompt: Build an empirical-replay RL hedger for an SPX options market maker (distributional TD3, CVaR objective) vs delta hedging and simulated-training variants. Skepticism: 3.1% CVaR gain reverses to 7-10% cost in rising markets on a single test path; require licensed book/flow depth via LSEG SDK for any live analogue and regime-conditional kill rules. Stop if depth unavailable. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
