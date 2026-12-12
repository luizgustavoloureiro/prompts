# OB - high-frequency-stock-market-order-transitions-during-us (2024)

Paper: https://arxiv.org/abs/2405.05634

Prompt: Replicate 'High-Frequency Stock Market Order Transitions during the US-China Trade War 2018: A Discrete-Time Markov Chain Analysis' on entitled depth data: reconstruct the book point-in-time, model partial fills and adverse selection, stress latency and fees, and pre-commit to dropping it if net performance after costs is not positive out of sample. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
