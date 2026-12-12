# OB - microstructure-modes-var (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4831906

Prompt: Extract PCA microstructure modes from minute-coarse-grained order flow and returns and fit a VAR separating bid-ask symmetric liquidity modes from antisymmetric flow modes. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
