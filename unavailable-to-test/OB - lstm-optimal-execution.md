# OB - lstm-optimal-execution (2023)

Paper: http://arxiv.org/abs/2301.09705

Prompt: Build an execution research prototype splitting a large order into suborders to minimize transaction costs vs TWAP/VWAP, modelling book-walking impact. Simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); the SDK is open source but the feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, and state kill criteria before building.
