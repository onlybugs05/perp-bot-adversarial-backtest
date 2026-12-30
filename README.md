# Adversarial Backtest: Why Our L2 Whale-Wall Perp Bot Died (`-0.57R/trade`)

Most trading-bot repositories show equity curves going up and to the right. This one publishes the opposite: a **punitive adversarial backtest** that killed our own default L2 whale-wall strategy before scaling real capital.

- **Full Report:** [`ADVERSARIAL_BACKTEST_REPORT.md`](ADVERSARIAL_BACKTEST_REPORT.md)
- **Dataset:** 19 contiguous days of public Hyperliquid 1m candles + top-20 L2 snapshots (`2026-08-20` to `2026-09-07`, `27,360` minutes, `191,520` book rows) across 7 coins (`HYPE`, `BTC`, `ETH`, `ZEC`, `XRP`, `NEAR`, `STRK`). Zero parameter fitting.

## Headline Numbers

| Run | Trades | Win Rate | Net PnL | Expectancy | PF | Outcome |
|---|---:|---:|---:|---:|---:|---|
| Live `$5,000` account profile (`$8` risk, `$4,850` floor) | 33 | 27.3% | `-$146.58` | `-0.56R` | 0.49 | Halted Day 4 (`2026-08-23`) |
| No-floor diagnostic (full 19 days) | 121 | 26.4% | `-$549.06` | `-0.57R` | 0.48 | Out-of-sample `-$58.44` (19 trades) |
| 2x friction shock (fees + slippage + funding) | 120 | 27.5% | `-$1,011.70` | `-1.05R` | 0.31 | Fails completely |
| Liquid-fills bound (0 entry slip, 3 bps stop) | 127 | 25.2% | `-$294.10` | `-0.29R` | — | Still negative |

- **27 / 27** in-sample parameter perturbations (`±10%`, `±20%`) lost money.
- **1,000-shuffle Monte Carlo:** 99th-percentile max drawdown `12.40%`, ruin `100.0%` (`< $4,850`).
- **Why 6/8 live wins lied:** A `75%` win rate over 8 trades has a 95% Wilson CI of `[41%, 93%]` — statistically indistinguishable from a coin flip.

## Three Engineering Lessons

1. **Taker stop slippage wrecks tight-stop math.** Sizing for `7.5 bps` round-trip cost when real taker stops + slippage cost `15–25 bps` turned a planned `-1.00R` stop into **`-1.47R`** realized.
2. **Adverse selection hits resting limit walls.** Walls fill preferentially when they're about to break.
3. **Separate execution plumbing from alpha.** The strategy died, so we killed it — while keeping the async Rust WebSocket execution engine, dual-floor fee-aware risk guard, and `audit.py` harness.

## Source Kits & Proof

This repository only publishes the honest backtest report (MIT). If you want the **clean, secret-free Rust execution engine, market-data recorder, dashboard, and `audit.py` adversarial backtest harness**, see:

![Hypernova adversarial backtest summary and 26/26 cargo test proof](https://kits.onlybugs05.xyz/proof/hypernova-backtest-proof.png)

- **[Full Post-Mortem on onlybugs05.xyz](https://onlybugs05.xyz/posts/adversarial-backtest-rust-perp-bot/)**
- **[Free Perp Slippage & Realized-R Calculator](https://onlybugs05.xyz/tools/perp-slippage-calculator/)** · **[Free Wilson Win-Rate CI Calculator](https://onlybugs05.xyz/tools/wilson-win-rate-calculator/)**
- **[Free Sample Market Data (CSV / JSONL / Snappy Parquet)](https://github.com/onlybugs05/tickstream-sample-data)** — `1,965` live BTC/ETH/HYPE rows + `analyze.py`
- **[tickstream Recorder (`$59`, MIT)](https://kits.onlybugs05.xyz/tickstream-rust-recorder/)** — pure-Rust Hyperliquid + Binance USD-M Futures WebSocket → CSV/JSONL/Snappy Parquet (`9/9 cargo test`)
- **[Hypernova Rust Execution Kit (`$59`)](https://kits.onlybugs05.xyz/hypernova-rust-execution-kit/)** — `26/26 cargo test` passing, WebSocket streaming, dual-floor risk guard, Node.js dashboard & `audit.py`
- **[Lighter Zero-Fee Bot Kit (`$39`)](https://kits.onlybugs05.xyz/lighter-zero-fee-bot-kit/)** — Python `lighter-sdk` + Hyperliquid WS feeds (`5/5 pytest`, dry-run default)
- **[All-Access Bundle (`$99`, `$245` standalone value)](https://kits.onlybugs05.xyz/all-access-bundle/)** — all 6 verified archives incl. SolSight RWA Mobile, SolTerm Rust TUI & Catalyst-X bonus
- Browse everything: **[kits.onlybugs05.xyz](https://kits.onlybugs05.xyz/)**

*(No edge guarantees, no fake ROI curves — pure engineering starter kits with passing unit tests.)*
