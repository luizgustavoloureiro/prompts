# OB - robust-market-making-quote-or-not (2023/2025)

Paper: https://arxiv.org/pdf/2508.16588

Prompt: Build a robust market-making simulator where the agent may quote two-sided, refuse to quote, or quote single-sided, and test whether refusing improves return/Sharpe under adversarial volatility. Simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
