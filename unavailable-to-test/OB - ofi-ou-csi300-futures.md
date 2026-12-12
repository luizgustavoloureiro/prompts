# OB - ofi-ou-csi300-futures

Paper: https://ar5iv.labs.arxiv.org/html/2505.17388

Prompt: Test the Ornstein-Uhlenbeck order-flow-imbalance price model and quasi-Sharpe trigger on index futures; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
