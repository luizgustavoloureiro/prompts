# OB - deep-ofi-rl-trading (2023)

Paper: https://ar5iv.labs.arxiv.org/html/2311.02088

Prompt: Build multi-horizon order-flow-imbalance alpha forecasts feeding an RL execution/trading agent; skeptical of retail-profitability claims after spread and latency. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
