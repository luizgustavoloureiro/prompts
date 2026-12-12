# OB - treasury-order-flow-imbalance-amplification — Order Flow Imbalances and Amplification of Price Movements: Evidence from U.S. Treasury Markets (2025)

Paper: https://www.federalreserve.gov/econres/notes/feds-notes/order-flow-imbalances-and-amplification-of-price-movements-evidence-from-u-s-treasury-markets-20251103.html

Prompt: Build an intraday Treasury stress monitor from signed order-flow imbalance versus resting depth on interdealer platforms, which requires licensed order-book data not available here. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
