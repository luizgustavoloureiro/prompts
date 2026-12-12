# OB - polymarket-combinatorial-arb (2025)

Paper: https://arxiv.org/abs/2508.03474

Prompt: Build a scanner for prediction-market outcome sets whose YES prices sum away from $1 within/across dependent markets, netting fees/slippage. Skeptical: claimed ~$40M extracted was concentrated in the 2024 US election cycle. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
