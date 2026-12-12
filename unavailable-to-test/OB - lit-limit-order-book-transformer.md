# OB - lit-limit-order-book-transformer

Paper: https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1616485/pdf

Prompt: Benchmark patch-transformer LOB forecasting across horizons against DeepLOB/ML baselines with leakage controls; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
