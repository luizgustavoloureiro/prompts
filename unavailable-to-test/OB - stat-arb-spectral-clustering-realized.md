# OB - stat-arb-spectral-clustering-realized (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4975855

Prompt: Build multi-view spectral-clustering stat-arb using realized volatility/beta from intraday data, ablated against daily-close-only clustering. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
