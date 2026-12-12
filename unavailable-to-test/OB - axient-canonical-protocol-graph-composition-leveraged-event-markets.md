# OB - axient-canonical-protocol-graph-composition-leveraged-event-markets (2026)

Paper: https://arxiv.org/abs/2610.02834

Prompt: Build 'Axient: Canonical Protocol-Graph Composition for Leveraged Event Markets: Single State Authority, Atomic Composition, Durable Sagas, and Exactly-Once Recovery' only with licensed order-book depth: extract the exact book features, event timing and queue/latency assumptions, include fees/spread/slippage/queue position, test out of sample after costs, and kill it if edge disappears at realistic latency or fill rates. Simulated books do not count as evidence. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
