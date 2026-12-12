# OB - model-free-passive-execution-shadowing (2026)

Paper: https://arxiv.org/pdf/2609.18019v1.pdf

Prompt: OB: Kill first if SHADOW-PPOV passive placement does not beat aggressive POV/VWAP after spread capture, fees/rebates, queue position, adverse selection and latency on held-out CME ES replay. Deterministic replay is not live matching: own orders change queue and other participants react. Latency sensitivity and cancel-mirroring realism are decisive. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
