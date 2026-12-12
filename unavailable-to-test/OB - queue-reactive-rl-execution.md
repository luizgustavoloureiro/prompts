# Reinforcement Learning in Queue-Reactive Models: Application to Optimal Execution (2025)

Paper: https://arxiv.org/pdf/2511.15262

Prompt: Build a queue-reactive simulator and Double-DQN execution agent versus TWAP/VWAP/Almgren-Chriss, implementation shortfall and adverse selection included; kill if gains vanish under shifted queue dynamics. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
