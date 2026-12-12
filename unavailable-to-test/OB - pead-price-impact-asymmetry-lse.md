# OB - pead-price-impact-asymmetry-lse (2023)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4453147

Prompt: Build: Test asymmetric PEAD and buy/sell price-impact asymmetry around FTSE 350 earnings using licensed LSEG order-book/trade depth via the LSEG Real-Time SDK (SDK open source, feed needs entitlement); never simulate depth. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
