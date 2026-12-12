# OB - hawkes-ofi-forecast (2024)

Paper: https://arxiv.org/pdf/2408.03594

Prompt: Build a Hawkes-process order-flow-imbalance forecaster from tick-by-tick depth. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
