# OB - european-best-bid-offer-ebbo (2026)

Paper: https://microstructure.exchange/papers/ebbo_20260313.pdf

Prompt: Rebuild nanosecond EBBO from ten venue direct feeds and measure execution at best price (79-86%) and fragmentation welfare loss. Licensed feeds; OB/no score. Skeptical: latency-adjusted REBBO construction choices drive the loss estimate. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
