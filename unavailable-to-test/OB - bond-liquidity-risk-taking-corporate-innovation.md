# OB - bond-liquidity-risk-taking-corporate-innovation (2019)

Paper: https://doi.org/10.1108/ijmf-02-2019-0060

Paper claim (abstract/summary, unproven until replicated): Purpose The purpose of this paper is to investigate how market liquidity condition of corporate bonds can affect firm investment policy, specifically its risk taking, via the disciplinary function of trading. Design/methodology/approach The paper uses fixed-effects OLS and Poisson regression for the baseline specifications. It also employs the introduction of TRACE in 2002 as an exogenous shock to bond trading infrastructure in a difference-to-difference framework to address endogeneity concerns and establish causality. Findings The paper documents a positive relationship between bond illiquidity and firms’ risk taking, specifically a one standard deviation increase in Amihud illiquidity measure is associated with nearly 20 percent increase in exploratory investments compared to CAPEX. The shift in risk taking in turn increases firms’ innovation output to some extent. Research limitation

Prompt: Build and evaluate 'Bond liquidity, risk taking and corporate innovation' only with licensed Reuters/LSEG order-book depth via https://github.com/Refinitiv/Real-Time-SDK (EMA/ETA, MarketByOrder/MarketByPrice; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so - never fabricate book data. Include queue position, partial fills, adverse selection, fees and latency in the backtest. Show the RESULT of applying this strategy, not just code. Research only, no automatic trades; claims are unproven until replicated after costs.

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
