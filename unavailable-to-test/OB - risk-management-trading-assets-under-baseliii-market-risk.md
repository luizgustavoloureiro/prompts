# OB - risk-management-trading-assets-under-baseliii-market-risk (2023)

Paper: https://doi.org/10.55685/bcr.2023.45.1.1

Paper claim (abstract/summary, unproven until replicated): Interdependence in the global financial market makes banks’ financial soundness more essential. In addition, 2008 financial crisis revealed that financial institutions’ risk management was poor, making an updated risk regulation, namely the Basel III regulation. These changes in market risk regulation require banks to develop market risk management system in of step with Basel III standards. In 2019 report, Basel Committee estimated that the market risk charge was increased about 21.7% for the sample banks under Basel III standard. Since the market risk charges of Korean financial institutions can change when Base III market risk regulation introduces, this study investigates the change of market risk charge under the Basel III market risk regulation and explores the implications for the preparation of banks about market risk management system through the case review for a representative

Prompt: Build and evaluate 'Risk Management of Trading Assets under BaselⅢ Market Risk Regulation: A Case Review from a Korean Bank' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
