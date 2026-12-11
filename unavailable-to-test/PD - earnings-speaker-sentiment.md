# PD - earnings-speaker-sentiment (2026)

Paper: https://arxiv.org/abs/2604.13260v1

Prompt: Build a post-earnings research signal from speaker-weighted FinBERT sentiment in earnings-call transcripts (analyst/CFO/executive weights), controlling for earnings surprise. Research only, no automatic trades. This needs paid/licensed data named in the paper; if that data is unavailable, stop and say so — never fabricate it. Guard against look-ahead (only information available at decision time, including model training cut-offs), include transaction costs, test out of sample, and state kill criteria before building.
