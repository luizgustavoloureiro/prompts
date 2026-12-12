# OB - latency-exploratory-trading-bybit-binance (2025)

Paper: https://openurl.ebsco.com/contentitem/doi:10.1080/14697688.2025.2515933?sid=ebsco:plink:crawler&amp;id=ebsco:doi:10.1080/14697688.2025.2515933

Prompt: OB: Kill first if latency slippage/fail-to-fill models do not predict held-out live taker outcomes after fees, spread and adverse selection. Needs order-book snapshots plus own order submission/fill timestamps on Bybit/Binance; backtests assuming snapshot fills are exactly the bias studied. Report worsening by latency/vol/liquidity buckets. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
