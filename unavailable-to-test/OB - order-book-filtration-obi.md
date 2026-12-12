# OB - order-book-filtration-obi

Paper: https://arxiv.org/html/2507.22712v1

Prompt: Compare raw versus lifetime/update/delay-filtered order-book imbalance using correlation, regime and Hawkes diagnostics; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
