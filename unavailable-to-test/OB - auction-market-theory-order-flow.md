# OB - auction-market-theory-order-flow (2026)

Paper: https://arxiv.org/html/2609.13825

Prompt: Replicate skeptically: Auction Market Theory / Market Profile features (point of control, value area, volume delta divergence) as RL trading state. Paper claims very large ROI with deep drawdowns — treat as unproven, costs and tick-data realism decide. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
