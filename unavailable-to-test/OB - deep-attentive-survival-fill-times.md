# OB - deep-attentive-survival-fill-times (2023)

Paper: https://ideas.repec.org/p/arx/papers/2306.05479.html

Prompt: Convolutional-transformer survival model for limit-order fill-time distribution by level/tick regime; proper scoring vs Cox/Kaplan-Meier, then execution policy test with clean-up cost. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
