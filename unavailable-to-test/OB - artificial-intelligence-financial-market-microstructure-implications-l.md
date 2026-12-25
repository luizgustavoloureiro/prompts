# OB - artificial-intelligence-financial-market-microstructure-implications-l (2026)

Paper: https://doi.org/10.54254/2754-1169/2026.39205

Paper claim (abstract/summary, unproven until replicated): Market microstructure research is about the understanding of how trading rules, information asymmetries and the behaviour of the participants affect asset prices and market quality. The future of financial markets around the world is being transformed by artificial intelligence (AI). AI has reshaped market execution, transforming the dynamics of liquidity, price discovery, and market-making, from high-frequency trading (HFT) to deep learning and large language models (LLMs). This paper takes a holistic approach to synthesizing the role of AI in the markets, leveraging 15 fundamental papers and studies on classical market microstructure, algorithmic execution, deep learning order book forecasting, and decentralized finance (DeFi) game theory. This research considers AI as a new General-Purpose Technology (GPT) that augments the classical continuous auction models. This study then examines

Prompt: Build and evaluate 'Artificial Intelligence in Financial Market Microstructure: Implications for Liquidity, Price Discovery, and Systemic Risk' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
