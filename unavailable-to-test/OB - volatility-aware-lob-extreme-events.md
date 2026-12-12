# OB - volatility-aware-lob-extreme-events (2026)

Paper: https://arxiv.org/html/2607.17555v2

Prompt: Redefine extreme-event labels to include high-vol regimes in BTC LOB; XGBoost PR-AUC 0.40 vs 0.06 baseline. Skeptical: easier label, not necessarily tradable edge; require precision at actionable thresholds net of spread. No score: historical book depth is licensed data. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
