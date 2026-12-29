# OB - hidden-beauty-quadratic-market-scoring-rule-uniform-liquidity (2012)

Paper: https://doi.org/10.5750/jpm.v1i2.423

Paper claim (abstract/summary, unproven until replicated): For some applications, prediction markets that rely entirely on voluntary transactions between individual participants may provide insufficient liquidity to aggregate information effectively, especially where the number of participants is small. A solution to this problem is to rely on an automated market maker, which allows participants to buy from or sell to the house. Robin Hanson has described a class of automated market makers called market scoring rules. This Article examines a member of this class that has received little attention, the quadratic market scoring rule. Its prime virtue is that it provides uniform liquidity across the probability or prediction spectrum. Market participants will thus have the same incentive to do research that is expected to produce an expected change in the market prediction, regardless of the current prediction. Formulas are provided for implementin

Prompt: Build and evaluate 'THE HIDDEN BEAUTY OF THE QUADRATIC MARKET SCORING RULE: A UNIFORM LIQUIDITY MARKET MAKER, WITH VARIATIONS' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
