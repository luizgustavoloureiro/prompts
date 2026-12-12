# OB - china-hft-exact-match-orders-latency (2026)

Paper: https://m.qqplay.net/pdf/2610.33400

Prompt: Validate exact-match limit orders as HFT proxy in Shenzhen and latency DiD effects. Needs sampled order-level Chinese data; OB/no score. Skeptical: proxy may capture institutional algo slicing, not speed. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
