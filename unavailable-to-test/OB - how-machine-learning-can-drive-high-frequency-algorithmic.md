# OB - how-machine-learning-can-drive-high-frequency-algorithmic (2022)

Paper: https://doi.org/10.69511/ijdsaa.v4i4.97

Paper claim (abstract/summary, unproven until replicated): The objective of this paper is to present an innovative method, based on deep machine learning (DRL), to resolve the algorithmic trading issue of figuring out the perfect trading place at any time during a trading activity on the stock market. It presents a new DRL trading policy to maximize the Sharpe ratio performance indicator over a wide range of stock markets. Named the Trading Deep Q-Network algorithm (TDN), the famous DQN algorithm influences this new DRL approach and considerably adapts to the particular algorithmic trading issue in front of us. Training of the ensuing machine learning (RL) agent is completely based on the development of artificial trajectories from a small set of historical data on the stock market. The paper additionally proposes a new, much more rigorous performance assessment method to objectively evaluate the performance of trading methods. Promising results

Prompt: Build and evaluate 'How Machine Learning Can Drive High Frequency Algorithmic Trading for Technology Stocks' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
