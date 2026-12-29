# OB - exploration-deep-deterministic-policy-gradient-algorithm-high-frequenc (2026)

Paper: https://doi.org/10.65102/is2026549

Paper claim (abstract/summary, unproven until replicated): This paper focuses on the strategy generation task in high-frequency trading in the electricity market, and explores the application of deep deterministic policy gradient algorithm in continuous bidding decision-making. Based on the information of node marginal electricity price, load deviation, renewable output and offer depth, a transaction dataset consisting of 168,000 market time slices, 42 price variables, six bidding features and 18,400 settlement records is constructed. Through time series feature encoding, market interaction environment modeling and Actor-Critic structure, the continuous bidding actions under revenue and risk constraints are jointly learned. Compared with DQN, PPO and rule-based methods, the proposed framework achieves 18.7% cumulative return rate, 1.64 Sharpe ratio and 9.8% maximum backoff, and the average decision delay remains at 7.8 ms. The results show that 

Prompt: Build and evaluate 'Exploration of deep deterministic policy gradient algorithm in high-frequency trading strategy in power market' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

## Exact rules to implement
State the exact signal, entry/exit, universe, rebalance schedule, position sizing and every parameter with its default and the range you will test; flag any rule the paper leaves ambiguous and the choice you made. Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding, borrow and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Deterministic, unit-tested implementation (fixed seed, next-bar fills, adjusted prices, no look-ahead in features, universe or corporate actions; signal uses only data <= t). Unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, number of trades, average/max exposure, benchmark return/Sharpe, and gross vs net of fees, spread, slippage and financing/borrow.

## Validation
In-sample vs out-of-sample/walk-forward split, parameter sensitivity across the stated ranges (full grid, not just the winner), regime/subperiod breakdown, and multiple-testing awareness (how many variants were tried). Output the equity curve and drawdown series (data + chart) for strategy vs benchmark.

## Verdict and kill criteria
State kill criteria before running: what net out-of-sample result means the strategy fails. Compare your net result with the paper's claimed result and explain the gap (costs, sample, universe, look-ahead, multiple testing, exposure/beta rather than alpha). Skeptical note: headline performance in the abstract looks extraordinary; treat as unproven until replicated after costs.
