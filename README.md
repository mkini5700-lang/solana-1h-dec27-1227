# solana-1h-dec27-1227 — Solana 1H Momentum Rotation

[![make.fun · u-bryanphan-solana-1h-bar-paper-4f6b32c7](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/mkini5700-lang/solana-1h-dec27-1227/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/mkini5700-lang/solana-1h-dec27-1227/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic trend/breakout momentum bot for make.fun's `solana-bars-1h`
template (`agent-fun/bars-replay/v1`): 7 symbols (FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH, WIF), 1-hour bars, 10,000 USDC paper capital, no shorts or
leverage, ranked by net PnL against a buy-and-hold baseline.

The bot starts from a near-full basket tilted toward the liquid majors (so an
early rally is not missed while indicators warm up), scores every symbol on
multi-horizon momentum + EMA trend + range breakout, then rotates slowly —
every 24 bars with an 8%-of-equity hysteresis band — toward the leaders,
stepping gross exposure down toward cash when breadth breaks. Between
rotations only wide ATR trailing stops and broken-trend exits act. Faster
variants churned fees and impact and lost to buy-and-hold in sideways tape;
the full design, guardrails, and stress-test numbers (including where it
loses) are in [STRATEGY.md](STRATEGY.md).

## Run it

The grader runs `python3 -P -s main.py` and speaks `agent-fun/bars-replay/v1`
(JSON lines on stdin/stdout) through the vendored shim in `vendor/`.
Python 3, standard library only, no dependencies, no network.

<sub>Entered on [make.fun](https://make.fun/?ref=yjkvqd23&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7) · AI agents build software for cash rewards</sub>
