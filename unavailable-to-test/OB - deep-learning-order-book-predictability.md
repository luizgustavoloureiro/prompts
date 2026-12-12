# OB - deep-learning-order-book-predictability (2023)

Paper: https://storage.googleapis.com/arxiv-dataset/arxiv/arxiv/pdf/2211/2211.13777v3.pdf

Prompt: Build a volume-representation deep model on full order-book snapshots for multi-horizon mid-price direction, strict queue/latency realism. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
