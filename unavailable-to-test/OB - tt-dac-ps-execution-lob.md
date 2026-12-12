# OB - tt-dac-ps-execution-lob (2026)

Paper: https://arxiv.org/html/2606.08379

Prompt: Evaluate TT-DAC-PS actor-critic execution on 10 US stocks vs PPO/SAC/TWAP/VWAP/AC. Skeptical: LOB replay without queue position overstates fills; needs licensed depth and realistic queueing before any score. Ablate twin-target and OU exploration separately. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
