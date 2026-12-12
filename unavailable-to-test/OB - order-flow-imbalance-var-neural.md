# OB - order-flow-imbalance-var-neural (2024)

Paper: https://arxiv.org/pdf/2411.08382

Prompt: Build hybrid VAR + feedforward network forecasting order-flow imbalance/trading intensity from limit-order-book depth for HFT signal timing. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
