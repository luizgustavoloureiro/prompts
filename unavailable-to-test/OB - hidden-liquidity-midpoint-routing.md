# OB - hidden-liquidity-midpoint-routing (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4988855

Prompt: Build a TAQ-based hidden-liquidity detector identifying non-displayed/midpoint executions and an ML router predicting where price-improving hidden orders sit in real time. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
