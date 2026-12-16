# PD - llm-news-embeddings-expected-returns (2026)

Paper: https://arxiv.org/abs/2612.17923v1
Title: Expected Returns and Large Language Models
Focus: Trading / news embeddings (paid data)
Key finding (abstract): News embeddings (OSE/RIE): cash-flow news and expectation revisions most associated with next-day returns; continuation coexists with short-term reversal; earnings textual surprise predicts drift (abstract). Needs licensed US news corpus + earnings releases not in app.

Prompt: Research only, no trades, $0 spend. Show the RESULT of applying this strategy/audit, not just code. Luiz already has data access — do not pad with data-fetching instructions; use stored price history in personal-investment-intelligence where testable.

## Exact rules
If licensed news obtained: embed articles point-in-time, RIE attributes (cash-flow, expectation revision), signal = cross-sectional rank next day, long/short decile, daily rebalance with turnover smoothing 0.25/0.5/1, value- and equal-weight, cost 10/20bp per 100% turnover, earnings-drift sleeve separate. Until then: do not simulate news, do not score.
Flag any rule the paper leaves ambiguous and the choice made. No look-ahead in features, universe, corporate actions, timestamps or hyperparameters.

## Deterministic backtest
Fixed seed, next-bar fills, point-in-time universe, unit tests for signal timing/costs/position accounting. Same inputs must reproduce identical numbers.

## Results table (required)
Total return, CAGR, Sharpe, Sortino, max drawdown, win rate, turnover, number of trades, average exposure, benchmark return/Sharpe, and gross vs net of fees/spread/slippage/financing-borrow. Include cost-doubling sensitivity.

## Validation
In-sample vs out-of-sample and walk-forward splits stated before running; parameter sensitivity across every range above; regime/subperiod breakdown (bull/bear/high-vol, crisis windows in sample); multiple-testing note if many variants tried.

## Outputs
Equity curve and drawdown series (data + chart) for strategy vs benchmark; exposure and turnover over time.

## Verdict and kill criteria
Compare net OOS result with the paper's claimed result above and explain the gap (costs, sample, universe, look-ahead, selection/multiple testing). Kill criteria stated before running: abandon if net OOS Sharpe <= benchmark, edge exists only gross/in-sample/at one parameter, drawdown not improved at matched exposure, or turnover costs eat the gain. Claims unproven until replicated after costs.
