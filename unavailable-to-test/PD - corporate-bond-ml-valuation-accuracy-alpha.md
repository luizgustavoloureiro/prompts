# PD - corporate-bond-ml-valuation-accuracy-alpha (2026)

Paper: https://arxiv.org/abs/2612.21541
Title: Corporate Bond Valuation with Machine Learning: Model Choice and Investment Performance
Focus: Credit relative value
Key finding (abstract): Better ML valuation accuracy (gradient boosting best) not reliably better investment performance; similar-bond approaches outperform model-implied values, particularly from 2010 (abstract, via listing). Accuracy != alpha.

Prompt: Research only, no trades, $0 spend. Show the RESULT of applying this strategy, not just code. Luiz already has data access — do not pad with data-fetching instructions; use stored price history in personal-investment-intelligence where testable.

## Exact rules
UNAVAILABLE: needs paid corporate-bond trades/quotes (TRACE-like) + characteristics. If entitled: model-implied vs similar-bond cheap/rich portfolios, monthly rebalance, liquidity/cost haircuts, rating/duration neutralisation.
Flag any rule the paper leaves ambiguous and the choice made. No look-ahead in features, universe, corporate actions, timestamps or hyperparameters.

## Deterministic backtest
Fixed seed(s), next-bar fills, point-in-time universe, unit tests for signal timing/costs/position accounting. Same inputs must reproduce identical numbers; report seed dispersion for any ML/RL model.

## Results table (required)
Total return, CAGR, Sharpe, Sortino, max drawdown, win rate, turnover, number of trades, average exposure, benchmark return/Sharpe, and gross vs net of fees/spread/slippage/financing-borrow. Include cost-doubling sensitivity.

## Validation
In-sample vs out-of-sample and walk-forward splits stated before running; parameter sensitivity across every range above; regime/subperiod breakdown (bull/bear/high-vol, crisis windows in sample); multiple-testing note if many variants tried.

## Outputs
Equity curve and drawdown series (data + chart) for strategy vs benchmark; exposure and turnover over time.

## Verdict and kill criteria
Compare net OOS result with the paper's claimed result above and explain the gap (costs, sample, universe, look-ahead, selection/multiple testing). Kill criteria stated before running: abandon if net OOS Sharpe <= benchmark, edge exists only gross/in-sample/at one parameter/one seed, drawdown not improved at matched exposure, or turnover costs eat the gain. Claims unproven until replicated after costs.
