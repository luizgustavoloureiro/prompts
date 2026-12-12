# OB - queue-reactive-signal-driven-lob (2025)

Paper: https://arxiv.org/pdf/2506.11843

Prompt: Estimate multi-dimensional queue-reactive model with hidden efficient price and backtest liquidation. Needs L3 book data; OB/no score. Skeptical: MLE identifiability of hidden price vs intensities. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
