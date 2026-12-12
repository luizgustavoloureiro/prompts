# PD - rise-fall-cryptocurrencies-defining-economic-social-values-blockchain (2023)

Paper: https://arxiv.org/abs/2309.12322

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Build 'The Rise and Fall of Cryptocurrencies: Defining the Economic and Social Values of Blockchain Technologies, assessing the Opportunities, and defining the Financial and Cybersecurity Risks of the Metaverse' only if the paid/licensed data it needs is actually available: name the exact dataset, vendor fields and point-in-time timestamps, include costs/liquidity/borrow, walk-forward out of sample, and kill it if the effect is illiquid-only or vanishes after costs. until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: crypto / DeFi. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the venues/pairs/pools in the paper; fix exchange/chain, pair list and whether spot, perp or LP position.
- **Signal:** the paper's signal from data available at t (price, funding, on-chain, pool state); block/confirmation lag modelled explicitly.
- **Entry:** enter when the signal triggers; for AMM/LP, set range/width exactly as the paper specifies and record gas + pool fees at entry.
- **Exit:** exit on signal reversal, range exit, funding flip or the paper's stop; include withdrawal/unstaking delays if any
- **Rebalance / timing:** per the paper (hourly/daily/funding-interval); state timezone and funding timestamps.
- **Position sizing:** fixed fraction of NAV per position (base 5%, capped by pool depth / order-book depth); leverage only if the paper uses it, stated explicitly.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| lookback/window | paper default | 0.5x-2x |
| entry threshold | paper default | 0.5x-2x |
| range width (LP) | paper default | narrow/base/wide |
| leverage | paper default (else 1x) | 1x-3x max |
| gas/fee assumption | observed median | median / p90 |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: exchange/pool fees, spread, slippage vs depth, funding payments, gas, borrow/liquidation costs, bridge/withdrawal fees. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: BTC (or ETH) buy-and-hold and a spot-only/no-leverage version of the strategy, over identical dates and cost assumptions.

### 3. Results table (required output — fill every row)
| Metric | In-sample | Out-of-sample | Full period | Benchmark (full) |
|---|---|---|---|---|
| Total return (net) | | | | |
| Annualised return (net) | | | | |
| Annualised volatility | | | | |
| Sharpe ratio (net) | | | | |
| Sortino ratio | | | | |
| Max drawdown (peak-to-trough, with dates) | | | | |
| Win rate (% positive trades/periods) | | | | |
| Number of trades / positions | | | | |
| Turnover (annualised) | | | | |
| Average exposure (gross/net) | | | | |
| Gross return before costs | | | | |
| Total costs paid (% NAV) | | | | |
| Best / worst month | | | | |

Plus: equity curve (net, vs benchmark), drawdown curve, monthly/annual return table, and trade/position log summary.

### 4. Robustness checks
- **Parameter sensitivity:** re-run across the ranges in §1; report whether the result is a plateau or a single lucky point.
- **Regime breakdown:** bull vs bear vs sideways, high vs low funding, calm vs liquidation-cascade days, pre/post any venue/chain upgrade in sample; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Returns rely on leverage/funding that vanishes net of fees and slippage, or drawdown exceeds buy-and-hold out of sample.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
