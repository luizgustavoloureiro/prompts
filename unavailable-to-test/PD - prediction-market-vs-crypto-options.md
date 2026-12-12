# PD - prediction-market-vs-crypto-options (2026)

Paper: https://arxiv.org/html/2606.19517

Prompt: Build a matched-payoff monitor: Polymarket BTC threshold prices vs binary values implied by listed Binance/Deribit calls at same strike/maturity, with delta-hedged gap P&L after costs. Skepticism: three contracts and 287 hourly obs is tiny, and half-life ~4h may reflect stale option quotes; require synchronized NBBO and fee/borrow accounting. Needs paid crypto option history. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
