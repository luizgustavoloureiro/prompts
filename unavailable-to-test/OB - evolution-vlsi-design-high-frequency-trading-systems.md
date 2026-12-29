# OB - evolution-vlsi-design-high-frequency-trading-systems (2023)

Paper: https://doi.org/10.71465/ajesvd1301

Paper claim (abstract/summary, unproven until replicated): High-Frequency Trading (HFT) has transformed financial markets by enabling transactions within microseconds, creating an insatiable demand for low-latency, high-throughput hardware. The evolution of Very-Large-Scale Integration (VLSI) design plays a critical role in achieving these performance metrics. This paper explores the transformative journey of VLSI design methodologies in HFT systems, from custom ASICs to heterogeneous System-on-Chip (SoC) architectures. Key enablers such as pipeline optimization, clock gating, and physical layout refinement are examined alongside emerging trends in 3D integration and AI-assisted design. The paper also highlights the trade-offs in power, performance, and area (PPA) that continue to influence architectural decisions in ultra-low-latency environments.

Prompt: Build and evaluate 'The Evolution of VLSI Design in High-Frequency Trading Systems' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
