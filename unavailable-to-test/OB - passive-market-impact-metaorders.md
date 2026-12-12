# OB - passive-market-impact-metaorders (2024)

Paper: https://ui.adsabs.harvard.edu/abs/2024arXiv241207461O/abstract

Prompt: Build a passive (limit-order) metaorder impact model where information content per trade depends on available book volume, with closed-form impact-curve approximations for execution scheduling. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
