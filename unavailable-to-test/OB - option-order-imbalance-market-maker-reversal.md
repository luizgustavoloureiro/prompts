# OB - option-order-imbalance-market-maker-reversal (2025)

Paper: https://ideas.repec.org/a/wly/jfutmk/v45y2025i12p2377-2402.html

Prompt: SSE 50 ETF options: signed option order imbalance predicts reversal via market-maker inventory hedging in underlying. No score: needs licensed option order-flow/book depth; retail cannot observe maker inventory. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
