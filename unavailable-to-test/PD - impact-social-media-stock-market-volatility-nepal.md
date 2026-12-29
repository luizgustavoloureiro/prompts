# PD - impact-social-media-stock-market-volatility-nepal (2025)

Paper: https://doi.org/10.3126/njf.v12i2.83117

Paper claim (abstract/summary, unproven until replicated): This study examines the impact of social media on stock market volatility of Nepal. Stock market volatility is the dependent variables. The selected independent variables are social media activity, market fundamentals, investor sentiment, market liquidity and news coverage. The primary source of data is used to assess the opinions of respondents regarding social media activity, market fundamentals, investor sentiment, market liquidity and news coverage. The study is based on primary data. The primary data were gathered from 106 respondents through questionnaires. To achieve the purpose of the study, structured questionnaire is prepared. The correlation and multiple regression models are estimated to test the significance and importance of impact of social media on stock market of Nepal. The study showed a positive impact of social media activity on stock market volatility. It indicates t

Prompt: Build and evaluate 'Impact of Social Media on Stock Market Volatility of Nepal' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
