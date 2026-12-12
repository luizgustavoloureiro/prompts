# OB - multiasset-execution-cross-impact — Multi-asset optimal trade execution with stochastic cross-effects: An Obizhaeva-Wang-type framework (2025)

Paper: https://arxiv.org/pdf/2503.05594

Prompt: Simulate matrix-valued stochastic cross-impact/resilience and test whether trading an asset with no initial position genuinely hedges cross-impact after costs. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
