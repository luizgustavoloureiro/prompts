# OB - spoofing-tcn-triage (2024)

Paper: https://arxiv.org/abs/2403.13429

Prompt: Build weakly-supervised temporal-convolutional encoder flagging/ranking suspected spoofing episodes for expert review. No labeled real-world ground truth. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
