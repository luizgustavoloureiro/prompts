# Exploring Microstructural Dynamics in Cryptocurrency Limit Order Books: Better Inputs Matter More Than Stacking Another Hidden Layer (2025)

Paper: https://arxiv.org/html/2506.05764v2

Prompt: Build a research replication comparing Kalman/Savitzky-Golay preprocessing plus simple models versus DeepLOB on BTC/USDT LOB snapshots, with purged OOS splits; kill if simple models do not beat complexity net of costs. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
