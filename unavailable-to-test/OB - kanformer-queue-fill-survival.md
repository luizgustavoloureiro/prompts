# OB - kanformer-queue-fill-survival (2025)

Paper: https://arxiv.org/pdf/2512.05734

Prompt: Build a survival model for time-to-fill using book snapshots, agent actions and explicit queue position. Skeptical replication: Needs labelled agent-level order data most feeds lack; calibration needs OOS replication. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
