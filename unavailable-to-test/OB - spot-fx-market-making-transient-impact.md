# OB - spot-fx-market-making-transient-impact

Paper: https://arxiv.org/html/2601.13421v1

Prompt: Build the spot-FX dealer internalization-versus-hedging policy under transient propagator impact; research only, no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, model fees spread slippage queue position and latency, walk-forward OOS evaluation and kill criteria if the pure-internalization zone does not reduce hedging cost net of adverse selection.
