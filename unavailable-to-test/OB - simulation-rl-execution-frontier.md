# Right Place, Right Time: Market Simulation-based RL for Execution Optimisation (2025)

Paper: https://arxiv.org/html/2510.22206v1

Prompt: Build a reactive agent-based execution simulator testing whether RL policies sit on the Almgren-Chriss cost-risk frontier, deterministic seeds, impact/slippage decomposition; kill if simulator artefacts drive outperformance. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
