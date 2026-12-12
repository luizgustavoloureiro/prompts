# OB - closing-call-auction-order-flow-brazil (2026)

Paper: https://discovery.researcher.life/article/order-flow-and-price-formation-in-closing-call-auctions/fc97746b2ca43c3c9eff04090703502a

Prompt: Model B3 closing-auction returns from pre-auction limit-order imbalance and market-order aggressiveness, requiring licensed order-book depth via Reuters/LSEG. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
