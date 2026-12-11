# OB - delta-neutral-grid-market-making (2025)

Paper: https://www.scribd.com/document/1034656589/ssrn-6280958

Prompt: Build a delta-neutral spot-futures grid market-making simulator with volatility-adaptive spacing, inventory decay and circuit breakers. Skeptical: short test window, claimed Sharpe above 3. Simulation only. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
