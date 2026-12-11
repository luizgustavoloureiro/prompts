# OB - optimal-execution-resilience-uncertainty (2025)

Paper: https://arxiv.org/abs/2506.11813

Prompt: Build an execution scheduler where price-impact decay (resilience) is stochastic and liquidity regimes switch, parameterized by observed book shape. Skeptical replication: Theory/numerics, no live P&L; execution-cost lens, not alpha. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
