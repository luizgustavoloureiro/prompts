# OB - crypto-l2-liquidity-state-transitions (2026)

Paper: https://arxiv.org/html/2607.09230

Prompt: Build: Pre-event top-20 L2 liquidity-state classifier for BTC/ETH futures; does order flow add out-of-sample value beyond the state baseline? Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: ETH result materially stronger than BTC; do not generalize across symbols.
