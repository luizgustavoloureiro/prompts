# PD - finsmart-financial-sentiment-analysis-algorithmic-trading-through-mark (2026)

Paper: https://arxiv.org/abs/2607.28127

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Replicate 'FinSMART: Financial Sentiment Analysis for Algorithmic Trading through Market-Aligned Reinforcement Learning' skeptically with the licensed dataset named in the paper: no backfilled revisions, no survivorship-biased universe, factor-benchmark alpha after costs, and abandon if net out-of-sample alpha is insignificant. Skeptical note: headline performance in the abstract looks extraordinary; treat as unproven until replicated after costs. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: sentiment / news / alt-data. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the instruments covered by the data source in the paper; coverage/survivorship of the feed stated.
- **Signal:** the paper's text/sentiment/alt-data score with publication timestamp; trade only after the stated dissemination lag.
- **Entry:** enter long/short on score threshold/rank per the paper; stale-signal expiry stated.
- **Exit:** exit on score reversal, horizon expiry, or stop; overlapping signals netted by a stated rule
- **Rebalance / timing:** per the paper (daily/weekly typical); timestamp timezone and lag fixed.
- **Position sizing:** volatility-scaled, per-name cap; illiquid names filtered as in the paper.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| score threshold | paper default | quantile variants |
| dissemination lag | paper default | 0-2 sessions |
| holding horizon | paper default | 1d-3m |
| universe filter | paper default | liquidity variants |
| rebalance | paper default | daily/weekly |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage, borrow for shorts, data licence cost noted separately (not in returns unless paper includes it). Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: buy-and-hold universe and price-momentum baseline over identical windows, over identical dates and cost assumptions.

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
- **Regime breakdown:** news-heavy vs quiet periods, bull vs bear, earnings season vs not, feed-coverage changes; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Edge vanishes with realistic dissemination lag/costs or is driven by a handful of viral events.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
