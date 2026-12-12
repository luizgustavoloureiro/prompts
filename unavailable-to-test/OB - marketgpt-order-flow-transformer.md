# OB - marketgpt-order-flow-transformer

Paper: https://arxiv.org/pdf/2411.16585

Prompt: Evaluate GPT order-message generation inside a discrete-event LOB simulator against order-flow stylized facts; Research only no automatic trades; use licensed Reuters/LSEG depth via https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) and stop if unavailable, modelling fees spread slippage queue position and latency with walk-forward OOS evaluation and kill criteria if net edge vanishes.
