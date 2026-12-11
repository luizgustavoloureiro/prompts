# OB - value-of-retail-order-flow (2024)

Paper: https://nep.repec.org/nep-mst/2024-09-30

Prompt: Build a research model valuing internalized retail order flow vs public limit-order market making: adverse selection, inventory risk and revenue share. Warning/valuation lens only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
