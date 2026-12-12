# OB - carbon-lob-drl-hedge (2025)

Paper: https://ace.ewaoa.com/article/view/26411

Prompt: Build a deep-RL dynamic hedge for EUA carbon futures using book depth imbalance and energy covariates under cost/CVaR objective. Skeptical: strong claimed improvements, unvalidated venue. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
