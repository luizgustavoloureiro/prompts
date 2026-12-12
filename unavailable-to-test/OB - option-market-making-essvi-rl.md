# OB - option-market-making-essvi-rl (2025)

Paper: https://ArXiv.org/abs/2510.04569

Prompt: Build constrained-RL option market-maker controlling spreads, hedge intensity and arbitrage-free eSSVI surface deformations under CVaR limits; skeptical: simulated P&L is not live fill evidence. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
