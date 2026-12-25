# PD - media-market-sentiment-startups-ipo-study-initial-return (2023)

Paper: https://doi.org/10.47065/ekuitas.v5i1.3804

Paper claim (abstract/summary, unproven until replicated): This study seeks to investigate the impact of media and market sentiment on IPO initial returns in the Indonesian Stock Exchange from 2017 to 2022. With a prevalent occurrence of low IPO offering prices, initial price jumps on the first day of trading, and subsequent long-term price drops demands a robust explanation. While numerous studies have examined the impact of firm’s internal factors on IPO performance, these studies primarily concentrated on firm-level issues. By incorporating startups' dummy variable, we have placed particular emphasis on exploring the impact of the increasing number of startup firms' IPOs on the initial return. Given the increasing proliferation of IPOs among firms, our study aims to delve into their impact on initial returns by incorporating a dummy variable into our analysis, focusing on how these particular firms influence the initial return dynamics. Multi

Prompt: Build and evaluate 'Media, Market Sentiment and Startups IPO: Study of Initial Return in Indonesia Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha).
