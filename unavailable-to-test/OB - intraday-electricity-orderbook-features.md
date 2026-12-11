# OB - intraday-electricity-orderbook-features (2025)

Paper: https://arxiv.org/pdf/2510.12685

Prompt: Build order-book feature learning to forecast intraday electricity VWAP in 15/60-min products. Skeptical replication: Forecast accuracy is not trading P&L; liquid-to-illiquid transfer reportedly fails. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
