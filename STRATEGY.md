# Strategy & stress test — solana-1h-dec27-1227

Bounty: Solana 1H Bar Paper Sprint (Dec 27), slug
`u-bryanphan-solana-1h-bar-paper-4f6b32c7`, $2.03 USDC, top 10 paid
($0.64 / $0.44 / $0.30 / $0.21 / $0.15 / $0.10 / $0.07 / $0.05 / $0.04 /
$0.03), entries close 2026-12-29T00:00Z, final window the 3 whole UTC days
from the deadline (72 hourly bars), result due 2027-01-23T00:00Z. Field was
1,071 submissions at build time; the practice cut keeps the top 500 dev
scores for the final.

## Template / guardrails (hard gate, from the official requirements)

- Harness `agent-fun/bars-replay/v1`, no network, each entry run twice and
  the two action logs must match byte for byte.
- Universe FARTCOIN / JITOSOL / POPCAT / RAY / SOL / WETH / WIF, 1h bars,
  capital 10,000 USDC, latency 1 bar (orders fill at next bar's open),
  fee 10 bps, slippage 5 bps plus pool-depth price impact, min notional
  1 USDC, max weight 2500 bps per symbol, max 10 open positions, max 16
  orders per bar, no shorts, no leverage, no warm-up bars.
- **Guardrails: at least 8 trades and maximum drawdown ≤ 25%** (min distinct
  symbols 0). Entries missing the gate rank below every entry meeting it.
- A prize requires net PnL **above the house buy-and-hold baseline** on the
  final window, modelled locally as equal-weight buy-and-hold of all 7
  symbols. Hold-cash is $0 by construction.

## Design (trend / breakout momentum)

1. **Opening basket** on the first tradable bar: ~96% invested, tilted to
   liquidity (SOL/WETH 1.4, JITOSOL 1.3, RAY 1.0, memecoins 0.55, capped at
   23.5% per symbol, orders shrunk if estimated pool impact > 70 bps).
   Starting from the baseline avoids missing an early rally; tilting away
   from thin memecoins cuts the largest impact drag.
2. **Momentum score** per symbol: 1.2·ret6 + 1.8·ret12 + 1.4·ret24 +
   1.5·(EMA6/EMA18 − 1) + 0.8·(price/EMA18 − 1), plus a breakout bonus when
   the close clears the prior 12-bar high on expanding realised volatility,
   minus an extension penalty for chasing vertical moves.
3. **Slow rotation** every 24 bars (bars 24 and 48 of the final window)
   with an 8%-of-equity hysteresis band and $200 minimum trade: targets are
   softmax(score / 0.03) / volatility over symbols whose trend is not
   broken, capped at 23.5%; gross exposure follows breadth (0.96 broadly
   rising → 0.80 → 0.55 → 0.25 broadly falling), with a drawdown brake
   (gross ≤ 0.60 past −5% from peak, ≤ 0.30 past −9%).
4. **Hard exits** between rotations: trailing stop at 4.5 ATR (min 4.5%)
   from the position peak, or score < −0.06 with trend broken; 6-bar
   cooldown after an exit.
5. **Guardrail pacing**: the basket banks 7 trades immediately; if fills
   lag a 16-trade pace in a flat/sparse window, tiny probe round-trips
   (~0.6% of equity, sold/rebought on later bars) bank the count.

Revisions during the build, driven by the stress test below: v1 rebalanced
every bar (150–200 trades, median PnL deeply negative from churn); v2 every
6 bars with tight stops (still ~40 trades, sideways median −$406 vs
buy-and-hold −$83); v3 majors-tilted basket + 12-bar rotation (median −$77);
final v4 rotates every 24 bars with stronger concentration (median −$82 but
beats buy-and-hold more often, 130/300 vs 122/300, with a better upside
tail). A no-rotation basket beat buy-and-hold most often (134/300) but its
uptrend median was only +$192 vs +$933, too little tail for a top-10 place.

## Stress test (local simulator, synthetic data — stated honestly)

No dev-window bars were available locally for this build, so dev/stress
numbers come from a local harness simulator (next-open fills, 10 bps fee,
5 bps slippage, constant-product impact on assumed pool depths: majors
$1.5–3M, RAY $400k, memecoins $150–250k) over synthetic correlated 7-symbol
72-bar paths, 30 seeds per regime. Synthetic paths check behaviour and
guardrail compliance; they are not evidence of a real edge, and the assumed
memecoin depths may be thinner than the real pools (at 5× depth the same
bot's overall median improved from about −$99 to about −$19 in a variant
run).

| Regime (72 bars) | Bot PnL median | Bot range | Buy-and-hold median | Beat B&H | Trades min/med | Max DD |
|---|---|---|---|---|---|---|
| Uptrend | +$380 | −$394..+$1,657 | +$933 | 1/30 | 13/20 | 5.4% |
| Strong up | +$1,585 | −$341..+$3,935 | +$2,466 | 0/30 | 12/17 | 7.3% |
| Downtrend | −$269 | −$745..+$268 | −$1,301 | 27/30 | 14/18 | 7.4% |
| Crash | −$271 | −$827..+$651 | −$900 | 23/30 | 14/18 | 8.3% |
| Chop | −$95 | −$546..+$970 | −$10 | 16/30 | 14/20 | 5.8% |
| Sideways | −$222 | −$482..+$380 | −$83 | 10/30 | 16/22 | 5.2% |
| V-shape | +$126 | −$490..+$1,056 | +$636 | 10/30 | 14/22 | 5.6% |
| Spike then fade | −$263 | −$773..+$707 | −$893 | 24/30 | 14/20 | 7.8% |
| Flat / sparse bars | −$131 | −$350..+$210 | −$39 | 15/30 | 14/17 | 3.5% |
| Sector rotation | +$59 | −$451..+$1,247 | +$478 | 4/30 | 14/22 | 5.9% |
| **All 300** | **−$82** | **−$827..+$3,935** | — | **130/300** | **12 min** | **8.3% worst** |

Dev-like check: 136-bar synthetic downtrend paths (30 seeds) gave bot median
−$519 vs buy-and-hold median −$1,992, trades min 18 — the de-risking is what
carries a downtrend dev window, which matters for the top-500 practice cut.

Guardrail compliance in every stress window: trades ≥ 12 (gate 8, margin
+4 worst case), max drawdown ≤ 8.3% (gate 25%).

## Honest weaknesses / odds

- **No proven edge.** Overall median PnL is negative (−$82) and the bot
  beats buy-and-hold in only 43% of synthetic windows. It wins mainly when
  the final window falls or fades (down/crash/spike-fade: 74/90), where
  de-risking beats a fully invested baseline; in a broad rally buy-and-hold
  usually wins because the 25% per-symbol cap and majors tilt lag the
  high-beta memecoins, and in sideways tape rotation costs still bleed.
- A top-10 place in a ~1,071 field additionally needs the practice cut
  (top 500 dev) and a final window that is down/fading or led by the
  majors this bot concentrates into. Realistic odds are low; the entry is
  a cheap, guardrail-safe ticket with a genuine downside-protection angle,
  not a favourite.
- Parameters were tuned on synthetic regimes with assumed pool depths, not
  on the real dev window, so both the impact drag and the momentum
  parameters may be mis-calibrated for the actual pools.
- Local protocol test: hello + 72 batches + done through the vendored shim
  produced 72 replies, 15 orders, byte-identical across two runs.
