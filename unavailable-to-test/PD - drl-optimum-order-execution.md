# PD - drl-optimum-order-execution (2026)

Paper: https://ideas.repec.org/p/arx/papers/2601.04896.html

Prompt: PD: Kill first if the DRL policy cannot beat TWAP/VWAP/arrival-price Almgren-Chriss on identical held-out days after spread, fees, slippage and impact. Replicating the claimed risk/return gain needs intraday US equity trade/quote data and a realistic fill model; a simulator that fills at mid or ignores queue/latency proves nothing. Walk-forward by month and volatility regime, many seeds, report seed variance and worst-decile shortfall, not just mean. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
