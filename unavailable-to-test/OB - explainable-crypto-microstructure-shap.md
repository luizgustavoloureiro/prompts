# OB - explainable-crypto-microstructure-shap (2026)

Paper: https://arxiv.org/html/2602.00776

Prompt: Build a CatBoost 1-second Binance perpetual LOB feature library with SHAP stability checks, taker vs maker fills through a flash crash. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
