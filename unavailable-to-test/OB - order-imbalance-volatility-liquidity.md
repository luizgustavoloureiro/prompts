# OB - order-imbalance-volatility-liquidity (2023)

Paper: https://infoscience.epfl.ch/entities/publication/216a3912-e356-45a1-8bd9-751e0304423c

Prompt: Compute high-frequency (5-minute) order-imbalance volatility as an inventory-risk proxy and test whether it is priced in the cross-section and explains the spread-volume relation. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
