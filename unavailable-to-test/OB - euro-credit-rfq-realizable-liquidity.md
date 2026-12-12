# OB - euro-credit-rfq-realizable-liquidity (2024)

Paper: https://pure.hw.ac.uk/ws/portalfiles/portal/145263860/ssrn-4932885.pdf

Prompt: Build: Estimate RFQ fill probability and time-to-trade from dealer response structure, not just bid-ask. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: Platform-specific RFQ behaviour; liquidity here is execution certainty, not return alpha.
