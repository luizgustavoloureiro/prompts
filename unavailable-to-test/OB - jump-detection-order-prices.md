# OB - jump-detection-order-prices (2024)

Paper: https://arxiv.org/abs/2403.00819

Prompt: Implement one-sided microstructure-noise-robust jump detection on bid/ask prices and test whether detected jumps predict continuation vs reversal. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
