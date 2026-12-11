# OB - clusterlob-participant-clustering (2025)

Paper: https://arxiv.org/abs/2504.20349v1

Prompt: Build a prototype clustering market-by-order events into directional, opportunistic and market-making participants, then test cluster order-flow imbalance signals in 30-minute buckets vs unclustered imbalance. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
