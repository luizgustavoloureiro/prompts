# OB - polymarket-genesis-spread-dynamics (2026)

Paper: https://dspace.networks.imdea.org/bitstream/handle/20.500.12761/2065/Polymarket_Initial_Liquidity-3.pdf?sequence=1

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Replicate/test this claim skeptically: roughly 160k new Polymarket contracts start with empty books, spreads narrow mostly within first hour, category ranking by opening cost disagrees with ranking by price impact; test genesis market-making net of adverse selection, resolution risk and inventory lock-up. Data required: licensed order-book/message depth (Reuters/LSEG Real-Time SDK MarketByOrder/MarketByPrice or the paper's exchange feed); if unavailable, stop and say so, Pre-register kill criteria: edge vanishes at realistic latency, after fees/rebates/spread/queue position, or in the held-out regime).
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: order-book / execution. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs licensed order-book depth (Reuters/LSEG via the Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so — never fabricate book data or call simulated depth Reuters data.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the instruments/venues named in the paper (single-name or basket); fix the venue, tick size and session hours before testing.
- **Signal:** book state at decision time t only: spread, depth imbalance, queue position, recent trade sign/flow and the paper's exact state variables, all timestamped as received.
- **Entry:** post/cross only when the paper's signal crosses its threshold AND expected edge > spread + fees + estimated adverse-selection cost; record queue position at placement.
- **Exit:** cancel/replace on the paper's timeout, signal reversal, or when queue position deteriorates beyond the stated limit; flatten inventory by session end unless the paper says otherwise
- **Rebalance / timing:** event-driven (every book update the paper specifies); no bar aggregation unless the paper uses bars.
- **Position sizing:** fixed clip size scaled by displayed depth (never >10% of top-of-book depth in the base case); hard inventory cap per instrument.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| signal threshold | paper default | 0.5x-2x paper value |
| max inventory (clips) | 5 | 1-20 |
| cancel timeout | paper default | 0.25x-4x |
| latency assumption | measured | 0 / 1ms / 10ms / 100ms |
| fee+rebate schedule | venue schedule | maker/taker both signs |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: fees/rebates, spread paid, slippage vs arrival mid, queue-fill probability, latency and adverse-selection markouts at 1s/10s/60s. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: passive baseline (join best bid/ask, no signal) and aggressive baseline (cross spread) on identical flow, over identical dates and cost assumptions.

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
- **Regime breakdown:** calm vs volatile sessions, wide vs tight spread, high vs low depth, news minutes excluded vs included; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Edge disappears at realistic latency or fill rates, or markouts stay negative after fees out of sample.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
