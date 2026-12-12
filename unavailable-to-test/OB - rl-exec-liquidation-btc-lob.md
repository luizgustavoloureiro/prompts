# OB - rl-exec-liquidation-btc-lob

Paper: https://arxiv.org/html/2511.07434v1

Prompt: Replicate impact-aware PPO liquidation versus TWAP/book-VWAP on identical timestamps and costs Be skeptical of extraordinary claims and require independent replication before any conclusion.; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
