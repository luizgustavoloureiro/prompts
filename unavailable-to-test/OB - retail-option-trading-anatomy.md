# OB - retail-option-trading-anatomy (2024)

Paper: https://papers.ssrn.com/sol3/Delivery.cfm/SSRN_ID4719771_code878308.pdf?abstractid=4682388&mirid=1

Prompt: Build a trader-level retail options diagnostic: concentration, short-dated purchases, near-absence of covered calls/protective puts, losses vs spreads. Skepticism: one broker's $15bn flow is not the market; heterogeneity across investor styles warns against a single fade rule. Needs licensed trade-level/book data via LSEG SDK; stop if unavailable, never fabricate flow. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
