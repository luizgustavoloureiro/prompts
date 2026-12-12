# OB - optimal-execution-intraday-energy-hawkes (2025)

Paper: https://arxiv.org/html/2504.10282v2

Prompt: Hawkes order-flow + transient impact execution vs TWAP/VWAP in German intraday power. Needs licensed EPEX order-book/trade feed (LSEG Real-Time SDK); no score. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
