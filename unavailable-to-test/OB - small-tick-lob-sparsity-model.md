# OB - small-tick-lob-sparsity-model (2024)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4983810

Prompt: Build a tick-size-aware book model classifying large/medium/small-tick names by sparsity/shape and switching quoting/execution model by relative tick size. Skeptical replication: Modelling paper, no demonstrated trading P&L. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
