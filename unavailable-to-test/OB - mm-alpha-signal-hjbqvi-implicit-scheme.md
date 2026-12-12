# OB - mm-alpha-signal-hjbqvi-implicit-scheme (2025)

Paper: https://arxiv.org/pdf/2512.20850

Prompt: Implicit scheme + policy iteration for impulse-control market making with alpha signal from market-order flow; stability/convergence vs explicit scheme, alpha decay and impulse cost sensitivity. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue position and latency, test out of sample after costs, state kill criteria before building. Research only, no automatic trades. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
