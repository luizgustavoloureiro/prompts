# OB - deep-reinforcement-learning-automated-liquidity-management-concentrate (2026)

Paper: https://doi.org/10.64030/3067-2457.03.01.02

Paper claim (abstract/summary, unproven until replicated): Concentrated automated market makers (cAMMs), exemplified by Uniswap v3, require liquidity providers (LPs) to actively manage price ranges to remain competitive against passive strategies. This paper presents the Automated Intelligent AMM (AIAMM) framework, which applies three deep reinforcement learning (DRL) architectures-Double Deep Q-Network (DDQN), Proximal Policy Optimization (PPO), and Soft Actor-Critic (SAC)-to the LP management problem. Under a rigorous IEEEcompliant experimental protocol (5 seeds × 500 episodes, curriculum learning, Bonferroni-corrected hypothesis testing), DDQN achieves statistically significant outperformance over a passive baseline: alpha = +$54.80 (95% CI: [41.19, 68.41]), Sortino ratio = 2.128, win rate = 41.2% at evaluation horizon T=500 (t = 7.896, padj < 0.001). PPO achieves borderline significance (padj = 0.009), while SAC remains non-significant. Earl

Prompt: Build and evaluate 'Deep Reinforcement Learning for Automated Liquidity Management in Concentrated Automated Market Makers: A Multi-Architecture Empirical Study' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
