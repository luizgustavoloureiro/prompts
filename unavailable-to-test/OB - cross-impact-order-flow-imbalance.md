# OB - cross-impact-order-flow-imbalance — Cross-Impact of Order Flow Imbalance in Equity Markets (2023)

Paper: https://arxiv.org/pdf/2112.13213

Prompt: Integrate multi-level order-flow imbalance across stocks to forecast minute-horizon returns, requiring licensed Nasdaq ITCH/LOBSTER depth data and latency-aware execution assumptions. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
