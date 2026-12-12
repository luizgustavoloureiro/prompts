# OB - algorithmic-mm-rough-volatility-lob

Paper: https://arxiv.org/html/2611.24028v1

Prompt: Test whether gradient-rule market-maker desks generate power-law order-flow memory and rough volatility; research only, no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, model fees spread slippage queue position and latency, walk-forward OOS evaluation and kill criteria if roughness signatures do not replicate out of sample.
