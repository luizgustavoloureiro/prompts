# OB - crypto-l2-liquidity-state-macro-events (2026)

Paper: https://arxiv.org/html/2607.09230

Prompt: Build a state-first model on Binance BTC/ETH top-20 L2 depth around macro-event windows predicting post-event liquidity-state transitions, admitting order-flow features only if they beat the pre-event liquidity-state baseline out of sample. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
