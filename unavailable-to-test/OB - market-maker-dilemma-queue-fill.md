# OB - market-maker-dilemma-queue-fill (2025)

Paper: https://ar5iv.labs.arxiv.org/html/2502.18625

Prompt: Build a maker research model of fill probability vs post-fill drift as a function of queue position and imbalance, with own-order queue tracking. Skeptical replication: Live-experiment fills may not generalize; overlaps adverse-selection themes. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
