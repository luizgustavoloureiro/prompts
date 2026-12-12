# OB - multilevel-spoofing-contrastive-detection (2025)

Paper: https://arxiv.org/html/2508.17086v2

Prompt: Build a multilevel spoofing detector with cascaded LOB encoder + supervised contrastive loss, but treat synthetic injection into LOBSTER as the weak point: report precision at realistic base rates, not just AUC, and kill it if gains vanish under different injection depths. Needs licensed L3 depth (Reuters/LSEG via Real-Time SDK); no score until real labelled cases exist. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
