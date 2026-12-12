# OB - deterministic-impact-execution-nasdaq-lob (2025)

Paper: http://applied-financial-mathematics.de/sites/default/files/Portfolio_liquidation_under_transient_price_impact___Applied_Mathematical_Finance.pdf

Prompt: OB: Kill first if unified instantaneous/permanent/temporary impact schedule does not beat Almgren-Chriss/Obizhaeva-Wang after spread/fees/queue/latency on held-out NASDAQ book data. Calibration needs limit-order-book arrivals/cancellations for 100 stocks; claimed ~8.8% saving must survive OOS days and participation caps. Research only, no automatic trades. Use licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice); SDK open source, feed needs entitlement. If licensed depth is unavailable, stop and say so - never fabricate book data. Include fees, spread, slippage, queue and latency, test out of sample after costs, state kill criteria first.
