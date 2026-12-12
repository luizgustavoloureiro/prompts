# OB - arl-multi-action-market-making

Paper: https://arxiv.org/html/2508.16589v1

Prompt: Build the adversarial RL multi-action market maker under Hawkes arrivals and variable volatility; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
