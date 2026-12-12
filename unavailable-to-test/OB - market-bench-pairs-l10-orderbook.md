# OB - market-bench-pairs-l10-orderbook (2025)

Paper: https://arxiv.org/abs/2512.12264

Prompt: Needs L10 order-book data for KO/PEP pairs benchmark; implement z-score pairs with queue/latency accounting vs mid-price fantasy. Charge spread, queue position and fees, OOS book days. Kill if executable fills erase mid-price PnL. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
