# PD - predicting-stock-market-trends-hybrid-svm-model-lstm (2019)

Paper: https://doi.org/10.35940/ijeat.a1106.109119

Paper claim (abstract/summary, unproven until replicated): In the financial world, stock trading is one of the most crucial activities. Investors make educated guesses to predict stock market trends by analyzing news, studying the company history, industrial history and a lot of other data. successfully predicting the stock market trends and investing in the right shares at the right time can maximize the investor’s profit or at least minimize the losses. Stock market price data is generated in huge volumes and is affected by various diverse factors. This work proposes two models to predict the stock market prices. The first model is an LSTM model that employs a backpropagation optimized LSTM network to forecast future stock prices. The second model is a hybrid model that combines an SVM model, KNN model and a Random Forest classifier using the Majority Voting algorithm to predict stock market trends. Both models have a sentiment analyzer to fac

Prompt: Build and evaluate 'Predicting Stock Market Trends using Hybrid SVM Model and LSTM with Sentiment Determination using Natural Language Processing' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
