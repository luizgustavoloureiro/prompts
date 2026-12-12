# OB - earnings-extended-hours-lob-liquidity (2025)

Paper: https://www.mendeley.com/catalogue/f312aa3d-f8f5-311b-8432-a0eafa4cc558/

Prompt: Test whether thinner extended-hours limit-order-book depth amplifies earnings-announcement price impact versus regular hours, using minute-level Nasdaq book slope/liquidity around announcements. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
