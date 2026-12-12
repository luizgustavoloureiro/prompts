# PD - detecting-toxic-flow-pulse-fx (2023)

Paper: https://arxiv.org/html/2312.05827

Prompt: PD: Kill first if PULSE toxicity prediction does not beat logistic/random-forest baselines out-of-sample on later FX flow net of spread, hedging impact and externalisation fees. Uses proprietary LMAX EUR/USD client data (2022); six clients is a tiny, selected sample. Online learning can drift: prequential evaluation and client-level holdout required. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
