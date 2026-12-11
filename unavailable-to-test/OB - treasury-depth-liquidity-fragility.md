# OB - treasury-depth-liquidity-fragility (2025)

Paper: https://www.federalreserve.gov/econres/feds/files/2025014pap.pdf

Prompt: Build a Treasury resting-depth fragility gauge to cut duration/widen execution limits before liquidity-cost spikes. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
