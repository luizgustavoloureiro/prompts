# OB - cex-dex-arbitrage-mev-origin (2026)

Paper: https://arxiv.org/abs/2604.15973

Prompt: Needs tick-level CEX order books matched to Ethereum blocks to size CEX-DEX arbitrage; use licensed depth (LSEG Real-Time SDK, feed entitled separately), not 1-minute candles. The claim that arb volume rivals total market activity demands trade-by-trade attribution, not heuristic wallet labels. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
