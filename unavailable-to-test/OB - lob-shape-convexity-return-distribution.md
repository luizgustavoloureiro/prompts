# OB - lob-shape-convexity-return-distribution (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4999426

Prompt: Build bid/ask slope-imbalance and convexity features from full depth to forecast return mean, skewness, variance and kurtosis. Skeptical replication: Ultra-high-frequency NYSE evidence; latency/fees may erase it. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
