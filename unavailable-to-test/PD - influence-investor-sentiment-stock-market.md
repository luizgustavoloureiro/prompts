# PD - influence-investor-sentiment-stock-market (2023)

Paper: https://doi.org/10.54254/2754-1169/42/20232078

Paper claim (abstract/summary, unproven until replicated): By combining economics, psychology, and neuroscience, behavioral finance aims to analyze how human emotions and biases influence financial decision-making. The research utilizes the Investor Sentiment Index (CICSI) as a tool to measure market sentiment and examines its correlation with variables such as IPO first-day returns, turnover rate, and new account openings. The findings demonstrate that investor sentiment significantly impacts market behavior. This suggests that individual emotions and cognitive biases play a crucial role in shaping market trends. These conclusions provide valuable insights for investors, financial analysts, and policymakers seeking to better understand and predict market behavior. By incorporating behavioral finance insights into traditional financial models, a more comprehensive understanding of financial markets can be achieved, enabling informed decision-mak

Prompt: Build and evaluate 'The Influence of Investor Sentiment on Stock Market' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
