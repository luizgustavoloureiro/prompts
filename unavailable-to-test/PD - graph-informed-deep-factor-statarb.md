# PD - graph-informed-deep-factor-statarb (2026)

Paper: https://arxiv.org/abs/2611.34209

Prompt: Needs CRSP point-in-time S&P500, 28 firm characteristics and FRED-MD macro; test GIDF residuals under Avellaneda-Lee s-score vs PCA/conditional autoencoder. Charge 5-15bp/side plus borrow, stitched OOS. Kill if graph-off ablation matches net Sharpe, as gross gap is small. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
