# The Inference-Compute Frontier for Limit Order Book Prediction (2026)

Paper: https://arxiv.org/html/2606.25986

Prompt: Build a research audit of the claimed LOB inference-compute power law and FastBiNLOB latency gains, treating extrapolation 56-2515x beyond fitted compute skeptically, fixed seeds and latency budgets; kill if the frontier fails OOS. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
