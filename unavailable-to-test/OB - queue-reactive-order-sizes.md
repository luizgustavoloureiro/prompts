# OB - queue-reactive-order-sizes (2024)

Paper: https://arxiv.org/pdf/2405.18594

Prompt: Queue-reactive simulator with state-dependent order sizes calibrated on German bond futures; check queue-shape/volatility stylized facts vs size-blind QR. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
