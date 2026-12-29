# OB - role-behavioral-biases-high-frequency-trading-evidence-stock (2026)

Paper: https://doi.org/10.54254/2754-1169/2026.ld31434

Paper claim (abstract/summary, unproven until replicated): With the widespread application of algorithmic trading and artificial intelligence in financial markets, high-frequency trading (HFT) has become an integral component of modern securities markets. Although HFT is characterized by high speed and automation, the trading strategies and algorithmic designs underlying these systems remain significantly influenced by human behavioral biases. Drawing on the behavioral finance framework, this paper provides a systematic review of recent domestic and international empirical studies on behavioral biases in high-frequency trading. The analysis focuses on the manifestations and transmission mechanisms of overconfidence, herding behavior, and the disposition effect in high-frequency traders’ decision-making processes. The literature review indicates that these biases may amplify short-term market volatility, weaken price discovery efficiency, and int

Prompt: Build and evaluate 'The Role of Behavioral Biases in High-Frequency Trading: Evidence from Stock Markets' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
