# PD - trading-cryptocurrencies-as-pandemic-pastime-covid-19-lockdowns (2021)

Paper: https://doi.org/10.3390/math9151771

Paper claim (abstract/summary, unproven until replicated): This paper examines the impact of COVID-19 lockdowns on Bitcoin trading volume. Using data from Apple mobility trends and several time-series econometric models, we find that investors became active participants during the COVID-19 pandemic period and traded more bitcoins on days with low mobility associated with lockdown mandates. These results remain robust after controlling for stocks and gold returns, the VIX index, and the level of attention and sentiment toward Bitcoin, as measured by Google search frequencies and the tone of Tweets discussing Bitcoin. These results suggest that when individual investors have ample free time on their hands, they trade cryptocurrencies as a pastime and use the Bitcoin market as a form of entertainment. Moreover, our results have important implications concerning investors’ herding behavior and overconfidence leading to noise trader risks and bubbles

Prompt: Build and evaluate 'Trading Cryptocurrencies as a Pandemic Pastime: COVID-19 Lockdowns and Bitcoin Volume' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
