# OB - t-kan-lob-alpha-decay — Temporal Kolmogorov-Arnold Networks (T-KAN) for High-Frequency Limit Order Book Forecasting: Efficiency, Interpretability, and Alpha Decay (2026)

Paper: https://ar5iv.labs.arxiv.org/html/2601.02310

Prompt: Replicate T-KAN vs DeepLOB on FI-2010 with latency, fees and queue position; treat the claimed 132.48% return at 1bp costs as extraordinary until independently reproduced. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
