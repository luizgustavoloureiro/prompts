# OB - order-exposure-iceberg-hft (2026)

Paper: https://resolve-he.cambridge.org/core/services/aop-cambridge-core/content/view/A8778663A0CCD6320E5E3F96BD13386F/S0022109025101282a.pdf/order_exposure_in_highfrequency_markets.pdf

Prompt: Build an iceberg/hidden-order exposure model predicting when agency algos vs HFTs hide size as a function of volatility, adverse-selection cost and relative tick size, using message-level exchange data. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
