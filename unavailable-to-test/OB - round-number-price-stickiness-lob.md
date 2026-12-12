# OB - round-number-price-stickiness-lob (2026)

Paper: https://www.paperpeel.com/paper/2610.34787

Prompt: Test residual stickiness at round numbers conditioning on displayed depth (occupation densities, hazards). Needs licensed LOB; OB. Skeptical: hidden/iceberg liquidity confounds depth conditioning. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
