# OB - execution-speculation-trade-signals (2023)

Paper: https://ideas.repec.org/p/arx/papers/2306.00621.html

Prompt: Model mutually-exciting limit/market flow with liquidity process + short-term signal; solve HJB numerically and test signal-timed execution vs TWAP, separating speculation PnL from execution saving. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
