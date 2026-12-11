# OB - metaorder-impact-zero-intelligence (2025)

Paper: https://arxiv.org/abs/2503.05254v1

Prompt: Build a Non-Markovian Zero Intelligence book simulator where limit-order sign probability depends on exponentially weighted mid-price return, and test metaorder price path and post-execution reversion. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
