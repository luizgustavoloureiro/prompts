# OB - auction-clearing-time-randomization — Clearing time randomization and transaction fees for auction market design (2024)

Paper: https://ideas.repec.org/p/arx/papers/2405.09764.html

Prompt: Model late-arrival gaming in periodic auctions and test randomized clearing times plus fee schedules for earlier order submission and smaller clearing-price distortion. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
