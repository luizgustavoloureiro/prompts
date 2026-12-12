# OB - non-atomic-arbitrage-defi (2024)

Paper: https://arxiv.org/abs/2401.01622

Prompt: Needs CEX and cross-chain DEX tick prices synchronized to Ethereum block times to measure non-atomic arbitrage; without licensed order-book data, on-chain legs alone cannot prove the off-chain hedge existed. With data, net out gas, failed txs and inventory risk across the non-atomic gap. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
