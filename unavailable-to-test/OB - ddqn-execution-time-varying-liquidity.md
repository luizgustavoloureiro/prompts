# OB - ddqn-execution-time-varying-liquidity — Reinforcement Learning for Optimal Execution when Liquidity is Time-Varying (2024)

Paper: https://arxiv.org/pdf/2402.12049

Prompt: Implement Double Deep Q-learning under Almgren-Chriss with stochastic temporary/permanent impact and benchmark against analytic schedules where available. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
