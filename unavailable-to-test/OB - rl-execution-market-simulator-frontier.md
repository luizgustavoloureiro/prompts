# OB - rl-execution-market-simulator-frontier — Right Place, Right Time: Market Simulation-based RL for Execution Optimisation (2025)

Paper: https://arxiv.org/pdf/2510.22206

Prompt: Train RL execution in a reactive agent-based simulator and compare its cost-risk frontier to Almgren-Chriss, with simulator-to-live gap as the kill criterion. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
