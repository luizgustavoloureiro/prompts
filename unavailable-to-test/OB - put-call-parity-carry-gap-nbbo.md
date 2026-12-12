# OB - put-call-parity-carry-gap-nbbo (2026)

Paper: https://arxiv.org/html/2604.19604

Prompt: Build a parity carry-gap monitor from minute NBBO SPX/RUT options: option-implied discount factors vs OIS, path-risk (vol x sqrt tau) explanation, margin/funding survival analysis. Skepticism: ~37bp median gap is compensation for capital and settlement risk, not free lunch; require licensed book depth via LSEG SDK, realistic margin calls, and stop if unavailable. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
