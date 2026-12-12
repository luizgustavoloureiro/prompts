# OB - stablecoin-arbitrage-effectiveness-run (2025)

Paper: https://sbfc.sydney.edu.au/2025/papers/SBFC2025_5E3_P243.pdf

Prompt: Uses granular Terra trade/order-book data across exchanges; requires licensed exchange book depth, never fabricate it. If available, measure arbitrage effectiveness decay before depeg and liquidity migration to Binance, with fees, spread, queue, transfer/mint-redeem frictions. OOS on USDC/sUSD/USDe depegs. Kill if early-warning only appears after peg already broken. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
