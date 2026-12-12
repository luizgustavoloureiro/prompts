# PD - cross-market-hedging-greeks-eurostoxx (2026)

Paper: https://www.dnb.nl/en/publications/research-publications/working-paper-2026/878-cross-market-hedging-in-high-frequency-lessons-from-the-greeks/

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: EMIR regulatory minute-level Euro STOXX options/futures MM portfolios: gamma/vol-adjusted delta offset within a minute, weakened retaining positive delta in Apr 2025 tariff turmoil; proprietary regulatory data, design hedge-ratio monitor only. Requires paid/proprietary data named above; if unavailable, stop and say so — Include transaction/borrow/financing costs where relevant, test out of sample, state This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: options / volatility. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the option chain/underlying in the paper (index or single names); fix expiry tenor, strike grid and roll rule.
- **Signal:** the paper's volatility/greeks signal computed from quotes at t (IV, skew, term structure, realized vol) with no future expiries or settlements.
- **Entry:** open the paper's structure (legs, strikes by delta/moneyness, tenor) only when the signal threshold is met; price every leg at bid/ask, never mid, in the base case.
- **Exit:** close/roll at the paper's tenor/delta/stop rule; delta-hedge on the paper's schedule and record hedge slippage separately
- **Rebalance / timing:** per the paper (daily/weekly/expiry cycle); state the exact roll calendar.
- **Position sizing:** premium-at-risk or vega budget per position (base: 1% NAV premium, capped vega); never naked-short beyond the paper's structure.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| entry tenor (days) | paper default | 7-90 |
| strike delta | paper default | 0.10-0.50 |
| delta-hedge band | paper default | 0 / 0.05 / 0.10 / 0.20 |
| IV/realized threshold | paper default | 0.5x-2x |
| roll days before expiry | paper default | 0-10 |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: bid/ask on every leg and hedge, fees, assignment/exercise, margin/financing, slippage on rolls. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: underlying buy-and-hold and a naive always-on version of the same structure (no signal filter), over identical dates and cost assumptions.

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
- **Regime breakdown:** low vs high IV regime, contango vs backwardation, calm vs crash months, expiry-week vs not; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Net premium bleed exceeds the paper's claimed edge, or tail loss (worst month) breaches the stated budget out of sample.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
