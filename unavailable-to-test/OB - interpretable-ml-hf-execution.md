# OB - interpretable-ml-hf-execution (2024)

Paper: https://arxiv.org/pdf/2307.04863

Prompt: Build interpretable fill-probability model with limit-order-flow imbalance, aggressiveness and priority-volume features for post-vs-cross execution choice. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
