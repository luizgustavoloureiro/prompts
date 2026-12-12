# OB - after-hours-retail-sitting-ducks (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3796812

Prompt: Build after-hours dashboard of odd-lot/retail venue flow around news measuring adverse selection and reversals. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
