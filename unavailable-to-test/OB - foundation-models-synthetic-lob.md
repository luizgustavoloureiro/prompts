# OB - foundation-models-synthetic-lob (2026)

Paper: https://arxiv.org/pdf/2610.20104v1

Prompt: Pretrain a GPT-style model on synthetic order-flow message streams with known latent regimes and test zero-shot transfer to licensed NASDAQ depth, checking regime decodability. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
