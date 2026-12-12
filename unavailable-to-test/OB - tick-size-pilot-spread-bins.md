# OB - tick-size-pilot-spread-bins (2025)

Paper: https://www.sciencedirect.com/science/article/pii/S1386418125000643

Prompt: Build tick-size regime simulator splitting stocks by pre-change spread to show where 5-cent tick helps vs harms. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
