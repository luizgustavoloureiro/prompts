# OB - tlob-dual-attention-lob (2025)

Paper: https://arxiv.org/html/2502.15757

Prompt: Build dual spatial/temporal-attention Transformer on LOB snapshots with horizon-debiased labels vs MLP baseline. F1 gains do not prove profit after spread/fees/latency. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
