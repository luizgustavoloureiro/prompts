# OB - optimal-execution-incomplete-information-hawkes (2024)

Paper: https://ideas.repec.Org/p/arx/papers/2411.04616.html

Prompt: OB: Kill first if Hawkes/hidden-liquidity policy does not beat TWAP/IS after spread, fees, queue position, latency and impact on held-out book data. Needs limit-order-book depth and order-flow events to infer hidden liquidity; trade prints alone cannot. Simulator-trained impulse control must be replay-tested with realistic matching and partial fills. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
