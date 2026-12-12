# OB - prediction-cross-platform-price-discovery (2026)

Paper: https://afajof.org/management/viewp.php?n=252560

Prompt: Build a cross-venue prediction-market lead-lag monitor where large-trade imbalance on the leading venue signals lagging venues. Skeptical: essentially one event; access/KYC and non-fungibility may block it. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so — never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
