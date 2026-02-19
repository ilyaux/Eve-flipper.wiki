# Scam Detection

Station Trading computes **SDS (Scam Detection Score)** in range `0..100`.
Higher SDS means higher manipulation/scam risk.

## SDS Formula (Current Implementation)

`CalcSDS` combines these signals:

| Rule | Score |
|------|------:|
| No buy orders | force `100` |
| Best buy < 50% of VWAP | +30 |
| Best sell > 200% of VWAP | +15 |
| Buy-book volume > 10x avg daily volume (7d) | +25 |
| Single buy order > 90% of buy volume | +15 |
| Single sell order > 90% of sell volume | +10 |
| No trades in last 7 days | +20 |

Score is capped at 100.

## Interpretation

| SDS | Interpretation |
|----:|----------------|
| 0-29 | Low risk |
| 30-49 | Caution |
| 50-100 | High risk |

In Station Trading UI:
- `SDS >= 50` is shown as high-risk style.
- `SDS >= 30` is warning range.

## How To Use It

- Keep **Max SDS** conservative (for example `<= 50`).
- Manually inspect suspicious books before execution.
- Use SDS together with volume/flow metrics and execution plan, not standalone.

## Limitations

- ESI market orders do not provide reliable order age metadata for stale-order checks.
- ESI order payload used by scanner does not include minimum-volume semantics.
- History is aggregate market history; it does not separate buy/sell aggressor flow directly.

## See Also

- [[Station Trading]]
- [[Metrics Reference]]
