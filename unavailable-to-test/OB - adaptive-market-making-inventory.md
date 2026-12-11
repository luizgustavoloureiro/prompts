# OB - adaptive-market-making-inventory (2024)

Paper: https://arxiv.org/pdf/2405.11444

Prompt: Build an adaptive market-making research prototype quoting bid/ask spreads that react online to market-order behaviour, with inventory liquidation cost, vs non-adaptive and fixed-distance quoting. Simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
