# PD - vae-iv-surface-option-pricing (2025)

Paper: https://arxiv.org/abs/2509.05911v1

Prompt: Compress SPX implied-volatility surfaces with a VAE into ten latents and price American and Asian options with an MLP, requiring paid SPX option quotes. Research only, no automatic trades. Needs the paid/licensed/proprietary data named in the paper; if unavailable, stop and say so — never fabricate it. Guard look-ahead with point-in-time timestamps, include costs/liquidity limits, test out of sample, state kill criteria first.
