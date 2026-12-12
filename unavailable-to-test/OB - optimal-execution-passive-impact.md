# OB - optimal-execution-passive-impact (2026)

Paper: https://arxiv.org/abs/2607.28323

Prompt: Build a passive liquidation quoter using fill-probability decay by quote distance and order-flow-impact response, balancing fill vs non-execution risk. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
