# PD - earnings-press-release-structure (2025)

Paper: https://arxiv.org/pdf/2509.24254

Prompt: Build a research model extracting textual structure from earnings press releases (FinBERT vs bag-of-words) to predict announcement-day returns, respecting release timestamps and market-open incorporation. Research only, no automatic trades. This needs paid/licensed data named in the paper; if that data is unavailable, stop and say so — never fabricate it. Guard against look-ahead (only information available at decision time, including model training cut-offs), include transaction costs, test out of sample, and state kill criteria before building.
