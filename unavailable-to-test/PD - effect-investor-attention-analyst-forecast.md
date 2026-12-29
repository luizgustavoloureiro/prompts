# PD - effect-investor-attention-analyst-forecast (2022)

Paper: https://doi.org/10.29189/kaiajfai.22.4.1

Paper claim (abstract/summary, unproven until replicated): [Purpose] This study examines whether there is an association between investor attention and analyst’s forecast. [Methodology] This study was conducted by using Google searching volume index of Korea listed firms over the period from 2011 to 2017. [Findings] The main findings as follow. First we find that the higher investor attention, the more significantly accuracy of analyst’s earnings forecast. Generally, analysts tend to respond in response to investors’ information needs, a higher investor attention in a particular entity also increases the information demand, which can be interpreted that analysts have incentives to provide more accurate earnings forecast to investors to maintain their reputation and compensation. Second, the higher investor attention, the less variance the analyst’s forecast error. This can be interred that as investor attention increases, analysts are tend to mo

Prompt: Build and evaluate 'The Effect of Investor Attention on Analyst’ Forecast' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
