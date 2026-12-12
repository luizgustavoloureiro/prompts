# OB - odd-lot-quotes-inside-nbbo (2025)

Paper: https://ideas.repec.org/a/oup/rfinst/v38y2025i3p661-711..html

Prompt: Replicate odd-lot quotes inside NBBO predicting prices (XGBoost) and the claimed profitable strategy. Needs licensed depth-of-book; OB/no score. Skeptical: profits likely die after fees, latency and queue priority; model all three. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
