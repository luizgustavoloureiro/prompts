# OB - book-trade-order-flow-timescales (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4971656

Prompt: Build volume-time book vs trade order-flow ML signals from NASDAQ depth and test whether predictability survives beyond 10ms after fees/spread. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
