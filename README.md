# prompts

Build prompts for financial-market strategy papers, from daily paper triage.

## Naming

- Testable in the investment app: `9.5 - momentum.md`
  - Score out of 10 first, then a short strategy name.
  - These can be tested with free/stored price history.
- Unavailable to test: no score, use a prefix instead.
  - `OB - short-name.md` — needs order-book depth data
  - `PD - short-name.md` — needs other paid/licensed data
  - A score would imply we tested it. We did not.

Unavailable-to-test files live in `unavailable-to-test/`.
Testable files live in `testable/`.

Each file is simple: a title, a link to the paper, and one build prompt.
Scores are triage implementability out of 10, not a performance promise.

## Why unavailable

Some papers need data the investment app does not have, for example
Reuters/LSEG market depth (order book), tick trades/quotes, earnings-call
transcripts, or on-chain flow data. The LSEG Real-Time SDK is open source
(https://github.com/Refinitiv/Real-Time-SDK), but the market-data feed
itself is licensed and needs entitlement. Without that feed, these
strategies cannot be honestly backtested here.

## Rules for every prompt

- Research only. Not a signal, not investment advice, no automatic trades.
- Never fabricate market data. Never claim delayed data is real-time.
- State costs, fees, spread, slippage, and latency assumptions explicitly.
- Guard against look-ahead bias: only use information available at decision time.
- Define kill criteria before building: what result means "stop, this does not work"?
- Findings from papers are as stated in abstracts unless the full text was opened.

## Index — unavailable to test (order book)

- [OB - adverse-selection-fill-timing](unavailable-to-test/OB%20-%20adverse-selection-fill-timing.md)
- [OB - asymmetric-information-pin](unavailable-to-test/OB%20-%20asymmetric-information-pin.md)
- [OB - order-flow-signal-extraction](unavailable-to-test/OB%20-%20order-flow-signal-extraction.md)
- [OB - transient-price-impact](unavailable-to-test/OB%20-%20transient-price-impact.md)
- [OB - cost-aware-rfq-inventory](unavailable-to-test/OB%20-%20cost-aware-rfq-inventory.md)

## Backfill — last 4 years (2023–2026, added 11 Dec 2026)

First backfill batch: 20 prompt files researched from papers of the last
four years — 10 OB, 5 PD, and 5 scored testable. This is a curated start,
not every paper published in that window. Daily triage keeps feeding it.

Unavailable to test, order book: clusterlob-participant-clustering,
rl-limit-order-execution, lob-simulation-knn-resampling,
lstm-optimal-execution, metaorder-impact-zero-intelligence,
microprice-tsetlin, boltzmann-price-imbalance,
adaptive-market-making-inventory, robust-market-making-quote-or-not,
deep-lob-forecasting.

Unavailable to test, paid data: chatgpt-news-momentum,
earnings-speaker-sentiment, text-to-alpha-disclosures,
earnings-press-release-structure, earnings-call-deep-learning.

Testable: 8.5 dynamic-stock-bond-gold-volatility-control,
8.0 network-momentum, 7.5 ou-pairs-trading,
7.0 crypto-volatility-managed-momentum,
6.5 gold-trend-momentum-forecast-to-fill.

## Backfill batch 2 (added 11 Dec 2026)

20 more prompt files from the last four years: 5 OB, 8 PD, 7 scored
testable. Themes: Hawkes order flow, spoofability, options informed
trading and IV mispricing, factor residuals, trend-following systems,
perpetual-futures funding/basis, and insider purchases.

## Backfill batch 3 (added 11 Dec 2026)

20 more prompt files: 4 OB, 9 PD, 7 scored testable. Themes: level-3
depth, ETF premium/discount, earnings drift and language, retail order
flow and routing, carry decay, volatility forecasting, low-risk
portfolio construction.

## Backfill batch 4 (added 11 Dec 2026)

20 more prompt files: 1 OB, 12 PD, 7 scored testable. Themes: merger
arbitrage, convertibles, systematic fixed income and credit, crypto
grid/stablecoin/cross-chain, index reconstitution costs, tax-efficient
factor investing. Batches continue without per-batch chat approval.

## Backfill batch 5 (added 11 Dec 2026)

20 more prompt files: 6 OB, 7 PD, 7 scored testable. Themes: microstructure queue/auction/tick-size, 0DTE and dispersion options, crypto momentum/reversal/arbitrage.

## Backfill batch 6 (added 11 Dec 2026)

20 more prompt files: 0 OB, 10 PD, 10 scored testable. Themes: equity anomalies (accruals, quality, issuance, crowding), events (lockups, dividends, spinoffs), momentum/reversal, portfolio optimizers.

## Backfill batch 7 (added 11 Dec 2026)

20 more prompt files: 2 OB, 8 PD, 10 scored testable. Themes: Treasury/electricity book depth, FX/commodity/bond signals, macro nowcasting, backtest leakage/validation methodology.

## Backfill batch 8 (added 11 Dec 2026)

20 more prompt files: 4 OB, 8 PD, 8 scored testable. Themes: prediction markets, carbon/climate, variance/credit risk premia, REIT/China/Japan/Brazil/India, pairs and commodity spreads.

## Backfill batch 9 (added 11 Dec 2026)

20 more prompt files: 3 OB, 9 PD, 8 scored testable. Themes: ML/AI methods — LOB transformers, LLM agents, GNN/alt-data, foundation models, conformal/Kelly/regime methods.

## Backfill batch 10 (added 11 Dec 2026)

20 more prompt files: 4 OB, 8 PD, 8 scored testable. Themes: market structure (circuit breakers, fractional, tick size, after-hours), lending/basis/systemic risk, leveraged ETF, overnight, bubbles, annuities.

## Backfill batch 11 (added 12 Dec 2026)

20 more prompt files: 4 OB, 8 PD, 8 scored testable. Themes: execution/microstructure (hidden liquidity, iceberg, MPC, metaorders), auctions, vol surfaces, credit/FX-swap/swap-spread, VWAP/intraday execution, commodity basis, structured-product hedging.

## Backfill batch 12 (added 12 Dec 2026)

20 more prompt files: 2 OB, 9 PD, 9 scored testable. Themes: equity events (CEO/CFO turnover, activism, ESG disagreement, guidance, short-selling, earnings options), factor timing/allocation, risk parity, vol control, currency hedging, retirement decumulation.

## Backfill batch 13 (added 12 Dec 2026)

20 more prompt files: 2 OB, 9 PD, 9 scored testable. Themes: crypto L2/LOB and AMM liquidity, shipping/REIT/NFT/token-unlock/cat-bond/housing/electricity/private-credit alt data, inflation/recession/FOMC macro signals, staking, natgas, carbon, causal/Hopfield methods.

## Backfill batch 14 (added 12 Dec 2026)

20 more prompt files: 1 OB, 10 PD, 9 scored testable. Themes: energy/battery/weather, green/sukuk bonds, MBS/CLO/covenant-lite, fraud/forensic screens, T-bill/repo scarcity.

## Backfill batch 15 (added 12 Dec 2026)

20 more prompt files: 0 OB, 13 PD, 7 scored testable. Themes: fund alpha/replication/flows, stablecoin/tokenized-MMF/RWA liquidity, distressed exchanges/backstops/LME, proxy voting, robust hedging/covariance, variance-swap premium.

## Backfill batch 16 (added 12 Dec 2026)

20 more prompt files: 0 OB, 13 PD, 7 scored testable. Themes: collectibles/art/wine/watches/cars, music royalties/IP, sports franchises, farmland/timber, invoice/P2P credit, life settlements, pharma royalties, litigation finance, infrastructure.

## Backfill batch 17 (added 12 Dec 2026)

20 more prompt files: 2 OB, 10 PD, 8 scored testable. Themes: equity factors/anomalies, PEAD variants, ML cross-section, retail imbalance.

## Backfill batch 18 (added 12 Dec 2026)

20 more prompt files: 3 OB, 9 PD, 8 scored testable. Themes: FX carry/hedging, vol selling, 0DTE, CDS/bond ETFs, yield curve, order-flow forecasting.

## Backfill batch 19 (added 12 Dec 2026)

20 more prompt files: 4 OB, 6 PD, 10 scored testable. Themes: crypto microstructure/funding, dark/0DTE gamma, Black-Litterman variants, allocation libraries, friction-aware portfolio RL.

## Backfill batch 20 (added 12 Dec 2026)

20 more prompt files: 1 OB, 2 PD, 17 scored testable. Themes: momentum/trend, stat-arb, vol-managed factors, HRP/network allocation, sector rotation, hybrid AI and bounce diagnostics.

## Backfill batch 21 (added 12 Dec 2026)

20 more prompt files: 1 OB, 10 PD, 9 scored testable. Themes: options/VRP harvesting, sovereign CDS and convertible basis, FX/commodity carry and momentum, bond-ETF discounts and AP/borrow frictions, leveraged-ETF allocation.

## Backfill batch 22 (added 12 Dec 2026)

20 more prompt files: 9 OB, 4 PD, 7 scored testable. Themes: order-book jumps/fills/auctions, RL execution and market making, crypto networks/AMM liquidity, earnings and index events, anomaly overlap, cross-asset carry.

## Backfill batch 23 (added 12 Dec 2026)

20 more prompt files. Themes: rates/credit/macro: RFQ liquidity, dealer inventory, EM credit, AT1 bail-in, QT, fallen angels, curve regimes.

## Backfill batch 24 (added 12 Dec 2026)

20 more prompt files. Themes: equity events: IPO sentiment/lockup, rights, payout, governance, tariffs/sanctions, loan fees, lobbying, advertising/R&D, elections/defense.

## Backfill batch 25 (added 12 Dec 2026)

20 more prompt files. Themes: crypto/derivatives/methods: L2 states, MEV, whale flows, dividend futures, validator/mining, VVIX, deflated-Sharpe search, conformal/shrinkage.


## Backfill batch 26 (added 12 Dec 2026)

20 more prompt files: 1 OB, 4 PD, 15 scored testable. Themes: equity factors/events: profitability/quality, buybacks/payout, short interest, sector rotation, ESG screens, EM/India equity, momentum state-switching, leveraged low-vol.

## Backfill batch 27 (added 12 Dec 2026)

20 more prompt files: 1 OB, 8 PD, 11 scored testable. Themes: rates/credit/FX/commodities/portfolio: term-premium duration, sovereign butterflies, crossover/fixed-income factors, EM spreads, FX hedging, commodity seasonality, risk parity/CVaR, stock-bond correlation regimes.

## Backfill batch 28 (added 12 Dec 2026)

20 more prompt files: 7 OB, 6 PD, 7 scored testable. Themes: microstructure/crypto/derivatives/methods: diffusion/T-KAN LOB, RL execution, auction design, option Greeks/variance swaps/vol surfaces, prediction-market calibration, perp basis/runs, AMM LVR, covariance cleaning.

## Backfill batch 29 (added 12 Dec 2026)

20 more prompt files: 8 PD, 12 scored testable. Themes: equity cross-section/factor timing audits, profitability/dividend/event studies, Brazil/Nordic/Italy value, equity-premium forecasting.

## Backfill batch 30 (added 12 Dec 2026)

20 more prompt files: 8 PD, 12 scored testable. Themes: term structure/term premia, sovereign spreads, dollar/carry, commodity/gold, vol-managed and leveraged-ETF filters, bond factor momentum.

## Backfill batch 31 (added 12 Dec 2026)

20 more prompt files: 7 OB, 7 PD, 6 scored testable. Themes: crypto LOB/execution queue models, 0DTE/gamma/deep hedging, implied-moment/VRP premia, perp funding design, LVR, conformal VaR, Sharpe overfitting audit, MEV.

## Backfill batches 32-34 (added 12 Dec 2026)

60 more prompt files in one push: equities/factors/events, rates/credit/FX/commodities/portfolio, microstructure/crypto/options/methods.

## Mega-batch (300 files, added 12 Dec 2026)

300 more prompt files in one push (25 OB, 153 PD, 122 testable): equities/factors/events, microstructure/execution, options/volatility, rates/credit/FX/commodities/macro, crypto/portfolio/ML. Deduped by normalized paper ID. Also duplicate cleanup: 13 duplicate files replaced with pointers to the kept file (697 files covered 684 unique papers before this batch).

## Mega-batch 2 (1000 files, added 12 Dec 2026)

1000 more prompt files in one push (34 OB, 428 PD, 538 testable): equities/factors/events/international, ML/alt-data, microstructure/execution/auctions, options/volatility, rates/credit/FX/commodities/macro, crypto/DeFi, portfolio/risk, trend/stat-arb. Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing files and within the batch.

## Mega-batch 3 (5000 files, added 12 Dec 2026)

5000 more prompt files in one push (692 OB, 1470 PD, 2838 testable): equities/factors/events/international, ML/alt-data, microstructure/execution/auctions, options/volatility, rates/credit/FX/commodities/macro, crypto/DeFi, portfolio/risk, trend/stat-arb. Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing files and within the batch.

## Mega-batch 4 (12500 files, added 12 Dec 2026)

12500 more prompt files (1080 OB, 3038 PD, 8382 testable), deep result-focused prompts: precise rules, deterministic backtest, results table (return/Sharpe/Sortino/drawdown/win rate/turnover/exposure vs benchmark, gross vs net), in-sample vs out-of-sample/walk-forward, parameter sensitivity, regime breakdown, equity/drawdown outputs, kill criteria, and comparison vs the paper's claimed result. Themes: equities/factors/events/international, ML/alt-data, microstructure/execution/auctions, options/volatility, rates/credit/FX/commodities/macro, crypto/DeFi, portfolio/risk, trend/stat-arb. Years widened to 2009-2026 (arXiv q-fin largely harvested for 2023-2026 in earlier batches). Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing files and within the batch.

## Mega-batch 5 (12500 files, added 16 Dec 2026)

12500 more prompt files including 18 daily-staged deep prompts (764 OB, 2657 PD, 9061 testable among the 12482 newly prepared), deep result-focused prompts: precise rules, deterministic backtest, results table (return/Sharpe/Sortino/drawdown/win rate/turnover/exposure vs benchmark, gross vs net), in-sample vs out-of-sample/walk-forward, parameter sensitivity, regime breakdown, equity/drawdown outputs, kill criteria, and comparison vs the paper's claimed result. Years 1990-2026 widened as needed. Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing staging/repo files and within the batch.

## Mega-batch 6 (12500 files, added 24 Dec 2026)

12500 more newly prepared prompt files (600 OB, 2568 PD, 9332 testable; the 117 daily-staged files of 16-24 Dec were pushed separately in commit 024c0edc and do not count toward this batch), deep result-focused prompts: precise rules, deterministic backtest, results table (return/Sharpe/Sortino/drawdown/win rate/turnover/exposure vs benchmark, gross vs net), in-sample vs out-of-sample/walk-forward, parameter sensitivity, regime breakdown, equity/drawdown outputs, kill criteria, and comparison vs the paper's claimed result. Years 1957-2026 widened as needed. Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing staging/repo files and within the batch.

## Mega-batch 7 (12500 files, added 25 Dec 2026)

12500 more prompt files including 15 daily-staged deep prompts of 25 Dec (508 OB, 2570 PD, 9407 testable among the 12485 newly prepared), deep result-focused prompts: precise rules, deterministic backtest, results table (return/Sharpe/Sortino/drawdown/win rate/turnover/exposure vs benchmark, gross vs net), in-sample vs out-of-sample/walk-forward, parameter sensitivity, regime breakdown, equity/drawdown outputs, kill criteria, and comparison vs the paper's claimed result. Years 1953-2026 widened as needed. Deduped by normalized paper ID (arXiv/SSRN/DOI) against existing staging/repo files and within the batch.
