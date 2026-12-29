# PD - are-all-text-news-just-noise-investors-impact (2023)

Paper: https://doi.org/10.2478/ethemes-2023-0007

Paper claim (abstract/summary, unproven until replicated): The paper demonstrates the power of alternative data. Relying on the indicators obtained by mining online publicly available news articles, authors analyze their impact on Bitcoin returns. This research shows that in the first quarter of 2022 Bitcoin returns could be explained by the sentiment of information obtained from news published on online portals. However, we find negative relation between Bitcoin news sentiment and its returns. Such result can be explained as anomaly of researched period which is characterized by inception of global political crisis caused by the war in Eastern Europe and turmoil on crypto market. Our research also confirms that the news about Ethereum, Bitcoins’ investment substitute, affected Bitcoin's returns as well. On the other hand, the obtained results show that there is no relation between the lexical readability of the news (i.e., the clarity with whic

Prompt: Build and evaluate 'Are All Text News Just a Noise for Investors? Impact of Online Texts on Bitcoin Returns' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
