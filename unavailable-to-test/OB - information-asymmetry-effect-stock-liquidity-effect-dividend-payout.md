# OB - information-asymmetry-effect-stock-liquidity-effect-dividend-payout (2024)

Paper: https://doi.org/10.20473/ajim.v5i3.55951

Paper claim (abstract/summary, unproven until replicated): The impact of market microstructure in shaping corporate governance has been distinguished in several previous research. Market Microstructure becomes prominent factor in emerging markets. This study tested the effect of market microstructure, in the scheme of stock liquidity, on dividend payouts. This study has set focus mainly on the impact of stock liquidity on the corporate payout policy. Later, the researcher examined the interaction given to the stock liquidity factor with information transparency and agency problem properties since the researcher believed that transparency is linked to the and, subsequently, affecting the corporate agents. This research examined observations using quantitative research method, Tobit regression on 256 non-financial firms of the Indonesian capital market during 2010-2018. Stock liquidity significantly impacted dividend policy. The result showed robu

Prompt: Build and evaluate 'Information Asymmetry Effect on Stock Liquidity Effect on Dividend Payout in Market Microstructure in Indonesia' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
