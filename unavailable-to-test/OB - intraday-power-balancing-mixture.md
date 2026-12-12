# OB - intraday-power-balancing-mixture (2025)

Paper: https://arxiv.org/abs/2402.01215

Prompt: Build a risk-averse intraday power strategy forecasting single-price imbalance with mixture models and modelling own price impact, requiring licensed intraday order-book depth. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
