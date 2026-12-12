# OB - sdhawkes-optimal-order-placement (2026)

Paper: https://arxiv.org/html/2610.37324

Prompt: Implement state-dependent Hawkes optimal quote placement (affine-in-inventory spreads) vs 1/2/3-tick fixed spreads; note paper itself loses to 2-tick benchmark on aggregate wealth, so require risk-adjusted win net of fees/queue, not headline outperformance. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
