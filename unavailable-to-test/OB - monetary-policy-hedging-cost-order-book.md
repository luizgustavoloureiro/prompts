# OB - monetary-policy-hedging-cost-order-book (2025)

Paper: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5058567

Prompt: Build: Measure FOMC-window changes in option spreads, depth and tail-hedge cost using licensed options order-book data. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: March 2020 estimates may not extrapolate to normal policy meetings.
