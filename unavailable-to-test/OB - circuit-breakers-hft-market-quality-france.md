# OB - circuit-breakers-hft-market-quality-france (2024)

Paper: https://core.ac.uk/outputs/599411877/

Prompt: Track HFT vs non-HFT liquidity around French trading halts 2016 SBF120. Full message data licensed; OB/no score. Skeptical: halt days are selected turbulent days; matched controls essential. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
