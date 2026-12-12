# PD - vol-indices-market-direction-ml (2024)

Paper: https://iris.univpm.it/bitstream/11566/326184/3/Campisi_Comparison-machine-learning-methods_2024.pdf

Prompt: RF/bagging direction forecasts from VIX/VIX9D/VIX3M/VIX6M etc, Bloomberg-sourced 2011-2022. Kill if accuracy/AUC edge over logit vanishes post-2022 or after transaction costs of flipping exposure. Research only, no automatic trades. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - never fabricate it or substitute look-ahead data. Point-in-time only, include costs and liquidity, test out of sample after costs, state kill criteria first. No score until licensed data exists.
