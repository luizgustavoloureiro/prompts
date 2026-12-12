# OB - differential-transformer-lob

Paper: https://mdpi-res.com/d_attachment/electronics/electronics-12-02943/article_deploy/electronics-12-02943.pdf?version=1688459461

Prompt: Benchmark differential-transformer LOB movement prediction on FI-2010 with horizon/tick-aware labels and leakage controls; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
