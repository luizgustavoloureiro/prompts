# OB - do-call-auctions-curtail-price-volatility-evidence-national (2015)

Paper: https://doi.org/10.1108/mf-10-2013-0292

Paper claim (abstract/summary, unproven until replicated): Purpose – The purpose of this paper is to empirically investigate whether call auctions which batch orders for simultaneous execution, may restrain stock market volatility. Design/methodology/approach – The authors use high-frequency data to investigate volatility changes following the suspension of opening and closing call auctions on the National Stock Exchange (NSE) of India in 1999. The authors evaluate this issue by considering both modelled and realised volatility. Using a GARCH approach the authors model intra-day volatility for the trading days preceding and succeeding the auction suspension. The authors also scrutinise return distributions to look for volatility changes during different parts of the day. Findings – When interpreted collectively, the empirical results suggest that the auction suspension was followed by reduced volatility particularly in the middle of the trading 

Prompt: Build and evaluate 'Do call auctions curtail price volatility? Evidence from the National Stock Exchange of India' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
