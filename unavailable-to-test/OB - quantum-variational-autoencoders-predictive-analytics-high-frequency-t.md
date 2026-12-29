# OB - quantum-variational-autoencoders-predictive-analytics-high-frequency-t (2024)

Paper: https://doi.org/10.54938/ijemdcsai.2024.03.1.319

Paper claim (abstract/summary, unproven until replicated): High-frequency trading (HFT) markets, characterized by high and frequent price fluctuations, necessitate the use of anomaly detection mechanisms to monitor the market and ensure the efficacy of the trading system. This paper aims to discuss the possibility of improving predictive analytics in HFT using quantum computing with the help of the Quantum Variational Autoencoder (QL-VAE). As a result, we propose a new direction for further research on quantum VAEs in HFT that involves their direct comparison with classical VAEs. The application of quantum models for mastering the intensive data flow of HFT is conditioned by the advantages of quantum computation in comparison to classical ones, which are more suitable for handling multidimensional data arrangements and intricate topologies. Our detailed study methodology involved examining various aspects of HFT data, such as order book features

Prompt: Build and evaluate 'Quantum Variational Autoencoders for Predictive Analytics in High Frequency Trading Enhancing Market Anomaly Detection' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
