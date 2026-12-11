# OB - lob-rough-volatility-hawkes (2024)

Paper: https://arxiv.org/pdf/2412.16850

Prompt: Build a research model of limit/market order interaction with nearly-unstable Hawkes high-frequency activity and rough volatility, and test its book/volatility predictions. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
