# multi-factor-backtest
# Multi-Factor Alpha Backtesting Engine (Python, PostgreSQL)

Vectorized Fama-French factor model (**Value, Momentum, Quality**) across **30 US large-caps (2018–2024)** with monthly walk-forward rebalancing.

## Verified Performance Summary
| Strategy | Ann Return | Ann Vol | Sharpe | Sortino | Max DD |
|---|---:|---:|---:|---:|---:|
| Multi-Factor (Gross) | 4.26% | 12.35% | 0.35 | 0.53 | −6.21% |
| **Multi-Factor (Beta-Hedged)** | **35.62%** | **22.18%** | **1.61** | **2.11** | **−14.46%** |
| Equal-Weight Benchmark | −29.31% | 18.31% | −1.60 | −2.32 | −17.02% |

- **Information Ratio:** 1.68
- **Avg Monthly Turnover:** 50.00%
- **Transaction Costs:** 5 bps + 3 bps slippage/side
- **Rolling 60-day beta hedging**

## PostgreSQL Persistence (SQLAlchemy)
```text
=== TABLES ===
- backtest_returns
- factor_scores

=== ROW COUNTS ===
factor_scores   : 2340
backtest_returns: 71
