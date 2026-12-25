# Adversarial Backtest: Hypernova L2 Whale-Wall Strategy

**Generated:** 2026-12-13 14:04 UTC  
**Data:** Hyperliquid 1-minute candles + top-20 L2 snapshots, 2026-08-20 to 2026-09-07, 7 coins (HYPE, BTC, ETH, ZEC, XRP, NEAR, STRK). The window is the latest contiguous block available in the public archive at run time; it was not selected for performance.  
**Account:** $5,000 start, $8 all-in risk/trade, $150 daily loss floor, $4,850 static floor (the live EVAL profile).  
**Risk interpretation:** the brief's "$150 max" is treated as the daily loss cap (3% of $5,000), matching `AccountConfig::evaluation`. It is **not** $150 per trade: with the exchange's 2x max leverage on HYPE/ZEC/NEAR/XRP/STRK, a 33-46 bp stop caps risk at roughly $33-45 per trade, so a $150-per-trade size is not executable on most of the universe.
**Bias control:** no parameter was fitted on any window. In-sample is the first 70% of the timeline; out-of-sample is the untouched last 30%.
**Scope:** this audits the default L2 whale-wall engine (`src/engine.rs`, `SCAN_COINS`) described in `AGENTS.md`. It does **not** audit the separate 1H Donchian `--swing` / `--eval-fast` mode, which is a different strategy on different data.

## Bottom line

**DEAD / DO NOT TRADE.**  
- The **$5,000 live-profile account** netted **$-146.58** on **33** trades and stopped at **2026-08-23 21:04** (low $4,853.42). It did not survive to the out-of-sample window.
- The **no-floor diagnostic** (not tradable) did **121** trades at **26.4%** win rate, PF **0.48**, net **$-549.06**, expectancy **-0.57R/trade**. Out-of-sample: **$-58.44** on **19** trades.
- **2x friction** net: **$-1,011.70**; **27/27** parameter perturbations lose in-sample; 99th-percentile Monte Carlo drawdown **12.40%**, risk of ruin **100.0%**.
- The repo's own 53-trade ledger is 34% WR / PF 1.03 in its PnL column, but its balance column ends **-$2,862 vs $100k**, the two columns disagree by $326, 27/53 losses are worse than -1R, and all 53 timestamps are corrupted. The headline proof is 8 described trades (6 wins), 95% CI **[41%, 93%]**.
- **Caveat:** public history is 1m L2 + 1m candles, not the live 100 ms book and 30 s tape. This audits the rules, costs and risk model; the exact microstructure edge remains unverified. Even the most permissive fill variant loses.

## 0. The uncomfortable caveat (read first)

The live bot does **not** trade 1-minute candles. It watches a 100 ms L2 stream and a 30-second trade tape, and it enters when a whale wall absorbs aggressive market orders. Public Hyperliquid history does not expose 100 ms books or 30 s tape for the whole test window. This audit uses the best public substitute: **once-per-minute top-20 L2 snapshots** plus **1-minute OHLCV**, with the 30 s tape replaced by a signed-volume proxy from the last closed minute.

So this report tests the **rules, risk model and execution economics** of the strategy. It cannot prove or disprove the specific 100 ms/30 s microstructure edge. That is itself a finding: the claimed edge is not reproducible from the repository or from public data. Any live result remains unverified. The 1m tape proxy may also reject valid live setups; the no-tape variant in section 10c is a deliberately permissive bound, and it still loses.

## 1. Method and punitive assumptions

| Item | Treatment |
|:--|:--|
| Decision time | At minute `M`, using only the L2 snapshot stamped `M` and the 1m candle that closed at `M`. |
| Entry | Limit at the detected wall, clamped inside the BBO. Fills only from bar `M` onward; 3-minute rest then cancel. |
| Intrabar ambiguity | If a bar touches both stop and target, the **stop is always assumed first**. |
| Entry friction | Maker fee 0.015% + 5 bps adverse-selection/queue penalty. |
| Take-profit | Maker fee 0.015% + 1 bp penalty. |
| Stop / forced exit | Taker fee 0.045% + 10 bps slippage + half the measured spread; slippage doubles on 1-minute range >= 1.2% or MAE <= -0.9R. |
| Funding | Actual Hyperliquid hourly funding at every :00 settlement, charged on notional. |
| Sizing | The live `src/risk.rs` formula: `qty = $8 / (price_risk + entry*7.5bps)`, lot-rounded, leverage-capped. |
| Account floors | $150 daily loss (reset 00:00 UTC) and $4,850 static floor. The live $10 emergency guard sits above both, so the effective stop is ~$4,860 and is treated as a permanent halt. |
| Selection | One position at a time; highest confidence signal wins; post-loss symbol cooldowns, 30-min 2-loss circuit breaker, quarantine and volatility pauses are all simulated. |

The entry/stop penalties are deliberately at the top of the range the audit brief asked for (0.05-0.15%). They are not best-case fills.

## 2. Data coverage and integrity

- Trading days in cache: **19**; minutes: **27,360**; book rows: **191,520**.
- Book-row coverage by coin: HYPE 100.0%, BTC 100.0%, ETH 100.0%, ZEC 100.0%, XRP 100.0%, NEAR 100.0%, STRK 100.0%.
- Coins: HYPE, BTC, ETH, ZEC, XRP, NEAR, STRK. ETH/XRP/STRK rarely produce a >=48% single-level wall, so most signals come from HYPE, ZEC, NEAR and BTC.
- Gaps are real Hyperliquid archive gaps; no row is forward-filled for execution. Missing book rows simply produce no decision that minute.
- The public L2 archive ends 2026-09-07; the most recent 96 days are not in this test. That is a data-availability cutoff, not a performance cut.
- 15-minute ATR and 24-hour range use only closed 15m bars; all 1m features are shifted one bar.

## 3. Primary result: the actual $5,000 account

| Window | Trades | WR | Net | Exp/trade | Exp R | PF | Max DD | Lose streak | Sharpe | Sortino | Worst day | Worst week | Avg hold |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 5k account | 33 | 27.3% | $-146.58 | $-4.44 | -0.56R | 0.49 | $169.85 (3.38%) | 8 | -6.61 | -5.44 | $-82.97 | $-146.58 | 18m |

Final realised equity: **$4,853.42** (net $-146.58). Lowest marked equity: **$4,853.42**. Last heartbeat: **2026-08-23 21:04**.

> **EMERGENCY CUSHION TOUCHED.** Equity came within $10 of the $4,850 floor. The live 1.5s guard would have market-closed and halted trading at that point; any later PnL in this table is not tradable.

Trades taken: **33**. The brief requires >=150 for a credible sample; the live account profile produced **33**. That alone is a fail on sample size.

The account was halted on **2026-08-23 21:04**, 15 days before the end of the data. Every number after that date exists only in the no-floor diagnostic; a real $5k account would not trade it.

## 4. Strategy edge diagnostic (no account kill-switch)

To measure the signal itself rather than the account's short life, the same run is repeated with the floors disabled, flat $8 risk, and a constant $5,000 sizing base. This is **not** a tradable account; it is the only way to see the full-period edge.

| Window | Trades | WR | Net | Exp/trade | Exp R | PF | Max DD | Lose streak | Sharpe | Sortino | Worst day | Worst week | Avg hold |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| in-sample | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| out-of-sample | 19 | 31.6% | $-58.44 | $-3.08 | -0.38R | 0.61 | $68.06 (1.36%) | 6 | -7.60 | -34.97 | $-31.39 | $-31.39 | 51m |
| diagnostic | 121 | 26.4% | $-549.06 | $-4.54 | -0.57R | 0.48 | $581.96 (11.59%) | 12 | -19.00 | -25.07 | $-82.97 | $-204.76 | 33m |

IS/OOS split: **2026-09-02 07:11** (13 days IS / 5 days OOS).

Expectancy as % of the $5,000 base: **-0.091% per trade** (diagnostic), **-0.062%** (OOS).
The diagnostic sample has only **121 trades**, below the 150-trade bar; treat all statistics as provisional.

Sharpe/Sortino are annualized from daily PnL; with this few trades they are noisy and should not be read as precise. Max DD is computed on the closed-trade equity curve.

### Walk-forward windows (diagnostic, equal time slices)

| Window | Trades | WR | Net | Exp/trade | Exp R | PF | Max DD | Lose streak | Sharpe | Sortino | Worst day | Worst week | Avg hold |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| WF1 Aug20-Aug23 | 32 | 28.1% | $-131.07 | $-4.10 | -0.51R | 0.52 | $154.35 (3.07%) | 8 | -18.47 | -33.45 | $-67.46 | $-131.07 | 18m |
| WF2 Aug23-Aug27 | 34 | 26.5% | $-156.20 | $-4.59 | -0.58R | 0.47 | $156.52 (3.13%) | 6 | -24.23 | -24.23 | $-70.07 | $-140.70 | 21m |
| WF3 Aug27-Aug31 | 24 | 29.2% | $-87.36 | $-3.64 | -0.46R | 0.56 | $102.91 (2.05%) | 6 | -36.57 | -36.57 | $-30.41 | $-64.06 | 54m |
| WF4 Aug31-Sep04 | 17 | 5.9% | $-173.38 | $-10.20 | -1.28R | 0.08 | $173.38 (3.47%) | 8 | -36.77 | -36.77 | $-54.61 | $-173.38 | 35m |
| WF5 Sep04-Sep07 | 14 | 42.9% | $-1.04 | $-0.07 | -0.01R | 0.99 | $46.93 (0.93%) | 4 | -0.18 | -0.30 | $-31.39 | $-31.39 | 57m |

## 5. Friction shock: 2x fees, 2x slippage, +0.5 bp/hour funding

| Window | Trades | WR | Net | Exp/trade | Exp R | PF | Max DD | Lose streak | Sharpe | Sortino | Worst day | Worst week | Avg hold |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| 2x fees+slip | 120 | 27.5% | $-1,011.70 | $-8.43 | -1.05R | 0.31 | $1,020.66 (20.38%) | 12 | -24.89 | -31.46 | $-126.94 | $-411.92 | 33m |

Net moves from $-549.06 to $-1,011.70. The strategy has **no real edge** under doubled friction.

## 6. Parameter sensitivity (in-sample only)

Every parameter is shifted +/-10% and +/-20%. No variant is selected; all are reported. A strategy that only works at one setting is overfit.

| Window | Trades | WR | Net | Exp/trade | Exp R | PF | Max DD | Lose streak | Sharpe | Sortino | Worst day | Worst week | Avg hold |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| baseline IS | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| wall_share x0.8 | 130 | 31.5% | $-414.47 | $-3.19 | -0.40R | 0.61 | $419.13 (8.37%) | 8 | -17.68 | -26.05 | $-78.22 | $-175.63 | 30m |
| rejection_ticks x0.8 | 105 | 25.7% | $-502.92 | $-4.79 | -0.60R | 0.46 | $526.20 (10.48%) | 13 | -25.87 | -29.24 | $-82.97 | $-207.86 | 29m |
| RR x0.8 | 105 | 26.7% | $-558.52 | $-5.32 | -0.67R | 0.38 | $571.74 (11.40%) | 12 | -31.56 | -35.16 | $-84.93 | $-267.52 | 26m |
| stop x0.8 | 104 | 22.1% | $-657.69 | $-6.32 | -0.79R | 0.35 | $678.97 (13.52%) | 10 | -32.09 | -37.37 | $-87.56 | $-350.48 | 18m |
| wall_share x0.9 | 111 | 27.0% | $-487.93 | $-4.40 | -0.55R | 0.49 | $500.57 (9.99%) | 14 | -22.32 | -22.94 | $-106.30 | $-238.65 | 32m |
| rejection_ticks x0.9 | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| RR x0.9 | 100 | 25.0% | $-533.52 | $-5.34 | -0.67R | 0.39 | $551.76 (11.00%) | 12 | -28.76 | -32.34 | $-84.65 | $-230.88 | 30m |
| stop x0.9 | 100 | 22.0% | $-600.63 | $-6.01 | -0.75R | 0.36 | $623.19 (12.41%) | 12 | -28.66 | -32.41 | $-86.46 | $-299.05 | 23m |
| wall_share x1.1 | 83 | 26.5% | $-380.84 | $-4.59 | -0.57R | 0.47 | $381.28 (7.62%) | 9 | -19.67 | -29.90 | $-71.95 | $-171.25 | 34m |
| rejection_ticks x1.1 | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| RR x1.1 | 100 | 23.0% | $-506.48 | $-5.06 | -0.63R | 0.44 | $534.78 (10.64%) | 12 | -23.86 | -27.13 | $-81.29 | $-224.73 | 32m |
| stop x1.1 | 105 | 27.6% | $-444.01 | $-4.23 | -0.53R | 0.51 | $486.95 (9.66%) | 12 | -22.07 | -23.82 | $-81.97 | $-189.63 | 34m |
| wall_share x1.2 | 78 | 25.6% | $-368.13 | $-4.72 | -0.59R | 0.46 | $368.13 (7.36%) | 10 | -18.48 | -25.99 | $-61.27 | $-211.87 | 26m |
| rejection_ticks x1.2 | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| RR x1.2 | 95 | 22.1% | $-472.16 | $-4.97 | -0.62R | 0.46 | $505.49 (10.04%) | 12 | -19.21 | -27.68 | $-90.20 | $-207.18 | 35m |
| stop x1.2 | 97 | 26.8% | $-406.53 | $-4.19 | -0.52R | 0.50 | $448.86 (8.90%) | 12 | -24.26 | -35.40 | $-63.40 | $-154.95 | 37m |
| ATR gate x0.8 | 103 | 24.3% | $-531.62 | $-5.16 | -0.65R | 0.42 | $554.90 (11.05%) | 11 | -26.12 | -29.47 | $-82.97 | $-256.46 | 25m |
| max BBO dist x0.8 | 104 | 26.0% | $-487.88 | $-4.69 | -0.59R | 0.46 | $511.16 (10.18%) | 13 | -23.54 | -28.71 | $-82.97 | $-188.96 | 29m |
| min notional x0.8 | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| tape dominance x0.8 | 115 | 27.8% | $-482.13 | $-4.19 | -0.52R | 0.51 | $505.40 (10.06%) | 8 | -22.72 | -29.70 | $-82.26 | $-207.57 | 31m |
| ATR gate x1.2 | 102 | 23.5% | $-545.05 | $-5.34 | -0.67R | 0.41 | $568.33 (11.31%) | 11 | -27.91 | -32.28 | $-82.97 | $-269.89 | 23m |
| max BBO dist x1.2 | 102 | 25.5% | $-490.62 | $-4.81 | -0.60R | 0.45 | $513.89 (10.23%) | 12 | -25.66 | -28.97 | $-82.97 | $-204.76 | 30m |
| min notional x1.2 | 102 | 25.5% | $-490.57 | $-4.81 | -0.60R | 0.45 | $513.85 (10.23%) | 12 | -25.65 | -28.97 | $-82.97 | $-204.75 | 29m |
| tape dominance x1.2 | 101 | 25.7% | $-479.28 | $-4.75 | -0.59R | 0.46 | $497.60 (9.92%) | 12 | -25.14 | -27.25 | $-82.97 | $-188.87 | 30m |
| documented 0.58 wall | 78 | 25.6% | $-368.13 | $-4.72 | -0.59R | 0.46 | $368.13 (7.36%) | 10 | -18.48 | -25.99 | $-61.27 | $-211.87 | 26m |
| no tape filter | 134 | 19.4% | $-876.88 | $-6.54 | -0.82R | 0.32 | $876.88 (17.54%) | 18 | -38.14 | -38.14 | $-107.89 | $-452.22 | 36m |
| true all-in sizing | 104 | 24.0% | $-356.40 | $-3.43 | -0.43R | 0.46 | $376.17 (7.49%) | 11 | -24.36 | -27.73 | $-58.38 | $-166.75 | 23m |

**27/27 perturbations lose money in-sample.** Best variant: true all-in sizing ($-356.40); worst: no tape filter ($-876.88).

## 7. Monte Carlo survival (1,000 shuffles)

- Trades per path: **121**. Starting equity $5,000; ruin = any point below $4,850.
- Median terminal equity: **$4,500.78**; 5th percentile **$4,431.40**; 95th **$4,574.08**.
- Max-drawdown median: **10.39%**; 95th percentile **11.79%**; 99th percentile **12.40%**.
- P(max DD >= 10%): **67.9%**; >=20%: **0.0%**; >=30%: **0.0%**; >=50%: **0.0%**.
- Risk of ruin (equity < $4,850 at any point): **100.0%**.

- Bootstrap 95% CI for expectancy: **[-6.61, -2.39] $/trade**; P(true expectancy > 0) ≈ **0.0%**.
- Bootstrap 95% CI for total PnL: **[-800, -290] $** over 121 trades.

Shuffling assumes trades are independent. They are not: losses cluster in the same regimes and the bot's cooldowns/circuit breakers create serial dependence. So this is a **lower bound** on tail risk, not an upper bound.

## 8. Performance by regime (diagnostic)

| BTC 24h trend | Volatility | Trades | WR | Net | PF | Exp R |
|:--|:--|--:|--:|--:|--:|--:|
| bear | high | 1 | 100.0% | $+15.79 | inf | +1.98R |
| bear | low | 15 | 6.7% | $-146.06 | 0.10 | -1.22R |
| bear | mid | 1 | 0.0% | $-10.80 | 0.00 | -1.35R |
| bull | high | 19 | 15.8% | $-142.97 | 0.25 | -0.94R |
| bull | low | 4 | 25.0% | $-18.52 | 0.46 | -0.58R |
| bull | mid | 2 | 50.0% | $+4.98 | 1.47 | +0.31R |
| chop | high | 23 | 39.1% | $-20.85 | 0.87 | -0.11R |
| chop | low | 40 | 25.0% | $-204.90 | 0.43 | -0.64R |
| chop | mid | 16 | 37.5% | $-25.72 | 0.78 | -0.20R |

Trend buckets: BTC 24h return > +1.5% (bull), < -1.5% (bear), else chop. Volatility buckets are the 33rd/67th percentile of BTC 1h realized range over the sample.

## 9. Per-symbol result (diagnostic)

| Coin | Trades | WR | Net | PF | Exp R |
|:--|--:|--:|--:|--:|--:|
| HYPE | 46 | 26.1% | $-211.87 | 0.47 | -0.58R |
| BTC | 7 | 28.6% | $-26.29 | 0.54 | -0.47R |
| ETH | 5 | 0.0% | $-57.63 | 0.00 | -1.44R |
| ZEC | 55 | 29.1% | $-213.98 | 0.54 | -0.49R |
| XRP | 3 | 33.3% | $-8.58 | 0.65 | -0.36R |
| NEAR | 5 | 20.0% | $-30.71 | 0.34 | -0.77R |
| STRK | 0 | - | - | - | - |

## 10. Where the money goes

| Component | Dollars | Per trade |
|:--|--:|--:|
| Gross price PnL | $-35.23 | $-0.29 |
| Exchange fees | $-118.98 | $-0.98 |
| Slippage + spread | $-394.92 | $-3.26 |
| Funding | $+0.08 | $+0.00 |
| **Net** | **$-549.06** | **$-4.54** |

Average realised stop: **-1.47R**. Average realised target: **+1.95R**. The live plan assumes -1.00R / +2.10R. The gap is the cost model: the bot sizes for a 7.5 bp round trip, but a taker stop plus 10-20 bps of slippage costs 15-25 bps.

## 10b. Claimed win rate vs recorded win rate vs this audit

The strategy's entire viability rests on a very high win rate. The 2.1R target only works if wins are frequent; with realistic costs the break-even win rate is far above the 15-35% observed.

| Source | Trades | Win rate | Net R/trade | PF |
|:--|--:|--:|--:|--:|
| AGENTS.md headline (Nov 8) | 8 | 75.0% | +1.19R | 5.73 |
| repo ledger (`logs/trades.json`) | 53 | 34.0% | -0.00R | 1.03 |
| this audit (1m proxy) | 121 | 26.4% | -0.57R | 0.48 |

With the realised average win **+1.95R** and average loss **-1.47R**, the break-even win rate is **43.0%**. The audit observed **26.4%**; the repo's own ledger observed **34.0%**. The claimed 75% is **41-49 points** above both.

Exit mix in the diagnostic: STOP 88, TARGET 32, STOP_GAP 1.

Leverage: median **0.39x**, max **0.40x**. Trades whose stop sat beyond the isolated liquidation price: **0**. At $8 risk the position is too small to be liquidated by leverage; gap slippage is the real tail risk, not maintenance margin.

## 10c. Is the cost model too punitive?

The most common objection is that 5-20 bps of entry/stop slippage is too harsh. The table below re-runs the same signals with much friendlier fills.

| Cost model | Trades | WR | Net | Exp R | Avg stop | Avg win | Break-even WR |
|:--|--:|--:|--:|--:|--:|--:|--:|
| Audit baseline (5/10 bps, high-vol 2x) | 121 | 26.4% | $-549.06 | -0.57R | -1.47R | +1.95R | 43.0% |
| Liquid fills (0 entry, 3 bps stop) | 127 | 25.2% | $-294.10 | -0.29R | -1.09R | +2.09R | 34.3% |
| Liquid + no 1m tape proxy | 170 | 19.4% | $-640.53 | -0.47R | -1.09R | +2.09R | 34.3% |
| True all-in $8 sizing | 123 | 25.2% | $-394.05 | -0.40R | -1.04R | +1.48R | 41.1% |
| Target-first on ambiguous bars | 121 | 26.4% | $-549.06 | -0.57R | -1.47R | +1.95R | 43.0% |

Baseline break-even win rate: **43.0%**; observed **26.4%**. Even with zero entry slippage and a 3 bps stop, the result remains **negative**. The cost model changes the magnitude, not the sign.

## 11. Audit of the repository's own "verified" claims

This is the part that matters more than any candle proxy: the repo's own evidence does not support the headline.

- `logs/trades.json`: **53** DEMO trades, win rate **34.0%**, profit factor **1.03**, PnL-column net **$+375.73**.
- The **balance column** tells a different story: final balance **$97,138.13** (**$-2,861.87 vs $100k**), peak **$101,008.21**, trough **$95,788.85**, max DD **$4,211.15 (4.21%)**.
- The two columns are **internally inconsistent**: the PnL column sums to **$+375.73**, but the balance column changes by **$+49.32** from the implied start ($97,088.81); a **$326.41** gap. The first recorded balance is already **$3,225 below $100k**, so earlier losses are missing from the ledger.
- Net R across the ledger is **-0.07R** (**-0.001R/trade**), not the claimed **+1.19R/trade**. The dollar profit is positive only because the risk unit is large and inconsistent: `net_pnl/net_r` implies **$306** per 1R (range $64-$610), not a fixed $8 or $150.
- **27/53** recorded losses are worse than **-1.00R** (worst -1.49R), contradicting the docstring that stops are 'strictly capped at 1.0R'.
- **53/53** rows have an exit timestamp only 1-4 microseconds after the entry timestamp, while `hold_time_seconds` is 19 s to 65 min. These timestamps cannot be exchange fills; they are reconstructed/polled snapshots.
- The file contains trades from 2026-11-29..2026-12-01, not the Nov 8 session. AGENTS.md says it is 'seeded with the verified Nov 8 live trades' — it is not.
- `proofs/nov8_verified_live_trades.json`: **16 rows**, but only **8 described trades** (the same trade is counted once per account).
- Win rate: **6/8 = 75.0%**; 95% Wilson interval **[41%, 93%]**. With 8 trades, this is statistically indistinguishable from a coin flip.
- Deduplicating by exact timestamp yields **10** keys because EVAL and DEMO record different entry/exit prices or times for the 'same' event (e.g. trade 8: 77.055 vs 77.073 entry), so these are not identical exchange fills.

## 12. How this blows up your account

1. **The stop is not a $8 stop.** The bot sizes for 7.5 bps of round-trip cost. A taker stop plus 10-20 bps slippage plus the spread costs 15-25 bps. On a 33-46 bps stop that is 0.4-0.7R of extra loss per stop. Realised stops in this test average **-1.47R**, not -1.00R.
2. **The 2.1R target is calibrated to the same too-low cost.** Realised targets are **1.95R**, not +2.10R. The claimed 'one win covers two losses' invariant is false after real friction.
3. **Maker entry is adverse selection, and the sample is concentrated.** A limit at a whale wall fills preferentially when the wall is about to break. The backtest assumes the fill and charges 5 bps; in live trading the fill is even more conditional. In this run, **101 of 121 diagnostic trades (83%)** came from HYPE and ZEC alone, so this is a bet on two alt books, not a diversified 7-coin system.
4. **The static floor is only ~17.5R wide.** The $150 daily floor minus the $10 emergency cushion leaves $140 / $8 = **17.5 full stops**. The strategy needs a high win rate immediately; a normal losing streak ends the evaluation before the edge can show. At the observed 15-35% win rate, it is a matter of days. The real Nov 8 account started at **$4,891.09**, only **$31.09** above the $4,860 emergency halt — **3.9 full stops**. Two stop-outs in the proof already consumed half of that.
5. **Daily floor is a strategy filter, not a safety net.** It cuts the account off after a bad day, which can lock in the bottom and prevent recovery. In this test it reduced trade count from 121 to 33 without improving the edge.
6. **The edge is unverified.** No historical 100 ms L2/30 s tape is in the repo. The in-sample/out-of-sample tables in AGENTS.md use 4-6 trades per bucket. The '145,686 ticks and 118,400 L2 snapshots' cannot be reproduced from any committed data.
7. **Documentation and code disagree.** AGENTS.md says `ZONE_SHARE_THRESHOLD = 0.58`; `src/engine.rs` uses **0.48**. It says a 25 bps stop floor; the code uses 33-46 bps after 100 prints. It says `MIN_RR = 2.0`; the code uses **2.10**. It describes a 3x fee buffer (~15.5 bps); the code adds only **2.5 bps**. Anyone auditing the documented strategy is auditing different code.
8. **Quarantine/cooldown/circuit-breaker parameters were fitted on a handful of live trades.** They add many degrees of freedom and make the backtest path-dependent. The sensitivity table shows the result is not stable across small shifts. The `regime_parameters` risk weights (0.75x/0.55x) are also **ignored**: `main.rs` hard-codes `combined_risk_mult = 1.0`, so the bot does not actually cut risk in drawdown.
9. **Funding is a one-way drag in the wrong regime.** Longs pay positive funding; the strategy has no funding-aware direction filter beyond a 90-second boundary block.
10. **Liquidation/leverage is not the main risk at $8 risk, but gap risk is.** A stop-market in a cascade can fill far through the stop; the 2x slippage branch models this and still likely understates a real liquidation wick.
11. **The trade ledger cannot audit execution.** Entry and exit timestamps are only microseconds apart in all 53 rows while `hold_time_seconds` says 19 s to 65 min. The bot appears to write both timestamps at record time, not at fill time, so there is no way to reconstruct slippage, queue position or fill quality from `logs/trades.json`.

## 13. Explicit assumptions

- 1-minute L2 snapshots are representative of the 100 ms book; they are not.
- The signed-volume split (`buy = volume*(close-low)/(high-low)`) is a proxy for the 30 s taker tape.
- The wall detected at minute M is still present when the order rests; there is no anti-spoof cancel except the 3-minute timeout.
- Maker fills are assumed when price touches the limit; queue position is not modelled beyond the 5 bps penalty.
- Exchange fees are Hypernova's published 0.015% maker / 0.045% taker. Hyperliquid's own fee schedule may differ.
- Slippage is stationary except for the 2x high-vol branch; real slippage is state-dependent and worse in cascades.
- Funding is the actual hourly Hyperliquid rate; the 2x-friction run adds 0.5 bp/hour adverse.
- The account is USD-sized, one position at a time, no compounding above the $8 unit (matching `AccountConfig::evaluation`).

## 14. Verdict

**DEAD / DO NOT TRADE.**

Under the live $5k risk profile, the account hit the $10 emergency cushion above the floor and the live 1.5s guard would have halted it. The diagnostic (floors off) is negative after realistic friction, and even the friendliest fill model is still negative. Out-of-sample has only 19 trades, so it cannot rescue the result. The repo's own ledger is not reliably break-even: its PnL column shows PF ~1.03 while its balance column ends **-$2,862 vs $100k** and the two columns disagree by $326. The headline proof is 8 described trades with a 95% confidence interval that includes a coin flip. This is not a survivable live strategy.

Summary numbers: account net **$-146.58** on **33** trades; diagnostic net **$-549.06** on **121** trades; OOS net **$-58.44** on **19** trades; 2x-friction net **$-1,011.70**.

## 15. Reproduce

```bash
cd research
python3 download_hl.py      # public Hyperliquid archive -> data/
python3 build_dataset.py    # -> cache/books.npy, cache/meta.parquet
python3 audit.py            # -> ADVERSARIAL_BACKTEST_REPORT.md
```

Files: `research/strategy.py` (execution engine), `research/audit.py` (this report), `research/build_dataset.py` (causal features), `research/download_hl.py` (public data). Cached data is git-ignored.
