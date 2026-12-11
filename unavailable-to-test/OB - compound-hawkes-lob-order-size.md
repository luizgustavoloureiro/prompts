# OB - compound-hawkes-lob-order-size (2023)

Paper: https://arxiv.org/abs/2312.08927v3

Prompt: Build a compound Hawkes limit-order-book simulator modelling both inter-event times and order sizes from a calibrated distribution, validate book dynamics vs replay. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
