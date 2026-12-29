# PD - long-short-term-memory-method-social-media-sentiment (2024)

Paper: https://doi.org/10.33005/itij.v2i1.13

Paper claim (abstract/summary, unproven until replicated): The stock market is a complex arena of interest yet uncertainty. Trading stocks, binaries, gold, and bitcoin is growing in popularity, but is prone to price fluctuations influenced by economic and political factors. Social media, particularly Twitter, is where views on companies are shared. Social media sentiment analysis can provide additional insights to evaluate potential future stock price movements, preventing unwanted speculation. The purpose of this research is to develop a Tesla stock price prediction model by integrating the Long Short-Term Memory (LSTM) method and social media sentiment analysis from Twitter to improve prediction accuracy. Stock price data is obtained from Kaggle and Twitter sentiment data is processed through pre-processing. Evaluation values such as Mean Squared Error (MSE) and Root Mean Squared Error (RMSE) are lower in the model with sentiment indicating th

Prompt: Build and evaluate 'Long Short Term Memory Method and Social Media Sentiment Analysis for Stock Price Prediction' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
