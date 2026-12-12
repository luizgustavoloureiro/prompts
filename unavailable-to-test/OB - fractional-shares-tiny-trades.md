# OB - fractional-shares-tiny-trades (2024)

Paper: https://www.sciencedirect.com/science/article/abs/pii/S0304405X2400059X

Prompt: Build detector for fractional retail footprints in TAQ, test liquidity/volatility prediction. Tape volume censored for fractional trades. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
