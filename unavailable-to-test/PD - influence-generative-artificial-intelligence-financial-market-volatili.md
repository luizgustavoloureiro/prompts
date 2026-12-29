# PD - influence-generative-artificial-intelligence-financial-market-volatili (2026)

Paper: https://doi.org/10.17261/pressacademia.2026.2029

Paper claim (abstract/summary, unproven until replicated): Purpose- This study examines the impact of generative artificial intelligence (AI) on key dimensions of financial market dynamics, namely volatility, liquidity, and return predictability. It emphasizes the dual role of AI as both an enhancer of informational efficiency and a potential source of short-term market instability. Methodology- The paper proposes an original AI-based sentiment indicator constructed using a hybrid large language model (LLM) framework that combines FinBERT and a GPT-4–class generative model. This sentiment index is analyzed alongside daily returns of major equity indices—S&P 500, NASDAQ, and STOXX 600—over the period 2018–2024. The empirical analysis relies on Principal Component Analysis (PCA), GARCH (1,1)-X models, and a Vector Autoregression (VAR) framework incorporating Amihud’s illiquidity measure, impulse response functions (IRFs), and forecast error varian

Prompt: Build and evaluate 'The influence of generative artificial intelligence on financial market volatility, liquidity, and predictability' only if the paid/licensed data it needs is available: name the exact dataset and point-in-time fields briefly, and if unavailable stop and say so - never fabricate it or substitute look-ahead/restated data. No score until licensed data exists. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
