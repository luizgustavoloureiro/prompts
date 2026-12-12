# OB - difflob-counterfactual-regime-generation (2026)

Paper: https://arxiv.org/html/2602.03776v1

Prompt: Regime-conditioned diffusion LOB generation (trend/vol/liquidity/OFI counterfactuals); validate controllable realism + downstream strategy ranking stability, not visual realism. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
