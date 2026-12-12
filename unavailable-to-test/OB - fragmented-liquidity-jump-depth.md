# OB - fragmented-liquidity-jump-depth (2026)

Paper: https://www.sciencedirect.com/science/article/pii/S1386418126000509?dgcid=rss_sd_all

Prompt: Build: Consolidated depth/fragmentation across venues to flag next-day jump intensity in S&P 500 names. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first. Skeptical note: '80% more jumps' claim needs out-of-sample, cost-aware validation.
