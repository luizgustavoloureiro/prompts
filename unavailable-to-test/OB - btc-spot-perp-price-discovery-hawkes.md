# OB - btc-spot-perp-price-discovery-hawkes (2026)

Paper: https://tommasozeri.github.io/research/btc-perp-spot-price-discovery/

Prompt: Uses full Binance best-bid-offer streams (Tardis) for spot and perp; requires licensed book/tick data, never simulate BBO. If available, replicate Hawkes information-share vs Hasbrouck/Gonzalo-Granger and test lead-lag execution with fees, spread, queue, latency and funding. OOS on non-first-of-month days. Kill if lead is sub-latency or fee-tier dependent. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
