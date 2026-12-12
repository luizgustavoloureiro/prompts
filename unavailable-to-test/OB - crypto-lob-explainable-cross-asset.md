# OB - crypto-lob-explainable-cross-asset (2026)

Paper: https://arxiv.org/abs/2602.00776v1

Prompt: Build a unified 1-second LOB/trade feature library (OFI, spread, depth, VWAP deviation) with CatBoost + SHAP across BTC/LTC/ETC/ENJ/ROSE perpetuals and test feature-importance stability across assets under taker and fixed-depth maker backtests. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
