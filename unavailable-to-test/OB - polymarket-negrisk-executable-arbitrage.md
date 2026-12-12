# OB - polymarket-negrisk-executable-arbitrage (2026)

Paper: https://arxiv.org/pdf/2608.00666v1

Prompt: Build a depth-aware Polymarket NegRisk scanner distinguishing payoff-space violations from protocol-executable conversions after fees/slippage. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
