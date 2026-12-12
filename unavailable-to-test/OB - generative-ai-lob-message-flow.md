# OB - generative-ai-lob-message-flow

Paper: https://arxiv.org/pdf/2309.00638

Prompt: Train/evaluate the autoregressive token-level LOB message generator in a replay simulator and check mid-price return realism; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
