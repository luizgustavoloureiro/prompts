# OB - painting-market-diffusion-lob — Painting the market: generative diffusion models for financial limit order book simulation and forecasting (2025)

Paper: https://arxiv.org/abs/2509.05107v1

Prompt: Build a diffusion/inpainting LOB simulator converting book states to images and validate stylised facts and execution slippage out-of-sample, not just visual realism. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
