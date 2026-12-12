# OB - orderfusion-intraday-power (2025)

Paper: https://arxiv.org/abs/2502.06830v2

Prompt: End-to-end orderbook encoding for ID1/ID2/ID3. Order-book: licensed German/Austrian intraday book required (LSEG Real-Time SDK); untestable on free indices, no score. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
