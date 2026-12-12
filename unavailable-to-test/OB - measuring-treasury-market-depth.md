# OB - measuring-treasury-market-depth (2024)

Paper: https://d.repec.org/n?u=RePEc:fip:fednls:97743

Prompt: OB: Kill first if depth measure does not predict price impact/execution cost for held-out Treasury trades after spread and fees. Needs interdealer order-book depth (BrokerTec-style) by tenor; trade prints cannot reconstruct book. Depth that vanishes on contact is not liquidity: test resilience after large trades and in stress windows. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
