# OB - discrete-prices-optimal-stock-price-splits (2023)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3763516

Prompt: Build: Estimate liquidity-maximising share price from tick/lot discreteness and split-announcement returns using licensed TAQ quote/order-book depth via the LSEG Real-Time SDK (SDK open source, feed needs entitlement). Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
