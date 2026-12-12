# OB - regime-isvm-btc-option-pricing (2023)

Paper: https://discovery.ucl.ac.uk/id/eprint/10169326/

Prompt: Uses high-frequency Deribit BTC options data; requires licensed tick/book history. If available, test MR-ISVM pricing/hedging vs SVI/Heston with regime labels formed only from past data, option spread/fees, perp funding delta hedge, and latency. OOS across vol regimes. Kill if regime clustering leaks future IV or gains vanish after bid-ask. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
