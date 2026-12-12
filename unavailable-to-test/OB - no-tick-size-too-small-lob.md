# OB - no-tick-size-too-small-lob

Paper: https://arxiv.org/html/2410.08744v1

Prompt: Model large/medium/small-tick books with the sparsity-aware Hawkes LOB and compare stylized facts by relative tick size; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
