# Same Book, Different Fills: Partial Identification of FIFO Execution from Aggregate Order Books (2026)

Paper: https://arxiv.org/html/2609.13597v3

Prompt: Build a FIFO sensitivity compiler showing how front/random/back cancellation allocation changes passive fill rates and shortfall from identical L2 paths, reporting ranges not point estimates; kill any single-number execution claim. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
