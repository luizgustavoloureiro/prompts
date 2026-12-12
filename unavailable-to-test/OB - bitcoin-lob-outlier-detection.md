# OB - bitcoin-lob-outlier-detection (2025)

Paper: https://arxiv.org/html/2507.14960v1

Prompt: Build: Benchmark robust covariance and other anomaly detectors on archived BTC book snapshots, false-positive rates reported. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: Reported 6.70% gain from only 26,204 records needs leakage/cost scrutiny.
