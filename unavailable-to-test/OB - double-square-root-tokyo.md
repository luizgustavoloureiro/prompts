# OB - double-square-root-tokyo (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5150916

Prompt: Replicate the double square-root impact law on trader-identified Tokyo order data, separating child-order impact from inverse-square-root decay. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
