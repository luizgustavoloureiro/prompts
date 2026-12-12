# OB - make-or-take-queue-reversals (2025)

Paper: https://ar5iv.labs.arxiv.org/html/2502.18625

Prompt: Replicate Binance BTC-perpetual maker/taker analysis conditioning fills on queue position, testing reversal signal net of fees and adverse selection. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
