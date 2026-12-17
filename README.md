# Free Solana Hourly — capitulation beam + multi-name clip sleeve (18 Dec edition, e8)

[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Unicatsolana/free-solana-hourly-cf30086b-r8/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Unicatsolana/free-solana-hourly-cf30086b-r8/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

Entry for the make.fun bounty
`u-kestrel-forge-free-solana-hourly-cf30086b` (Free Solana Hourly Bars:
72h Net PnL, 10 paid places, $0 fee). `main.py` speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout, standard library
only, deterministic. Orders decided on a bar fill at the next bar's
open; the harness flattens whatever is still held at the end of the
window. Every rule reads only bars already seen: no schedule fitted to
a known window, no lookahead, cold start in a fresh 72h window.

## Strategy

Four washout rules ranked snap/deep first, then mid, then fast; inside a
rank the highest 24-bar volatility first. Core seats are 24.9% of
current equity, at most 7 open positions across the seven symbols,
whole seats only, so wins compound into later seats.

| rule | trigger | take-profit | stop | max hold |
| --- | --- | --- | --- | --- |
| snap | close down ≥ 7.0% over 12 bars | +4.0% | −4.5% | 16 bars |
| deep | close down ≥ 5.5% over 24 bars | +2.7% | −3.0% | 20 bars |
| mid | close down ≥ 5.0% over 12 bars | +2.7% | −6.0% | 28 bars |
| fast | close down ≥ 3.0% over 8 bars | +3.45% | −6.0% | 24 bars |
| trend rider | close up ≥ 4.5% over 10 bars | +0.9% | −1.5% | 10 bars |
| clip sleeve | weakest names, close down ≥ 4.0% over 12 bars | +1.5% | −3.0% | 5 bars |

What changed from e7 is the clip sleeve. e7 held at most one clip and
only while cash still covered two core seats. e8 holds up to three
clips at 2% of equity each, in any of the seven symbols the core
passed on, with no cash reserve held back. One clip is sold early if a
core candidate is blocked by cash.

Buys fund from cash actually held: a sell decided this bar credits
its proceeds only after this bar's buys fill, so no entry is sized
against pending proceeds. The rest carries over from e7:
depth-scaled take-profits, breakeven and trailing exits,
fill-price caps (buys 60 bps, sells 60 bps, trend rider 90),
progressive cold-start lookbacks, snap/deep-only entries from trading
bar 56, a 10% deeper trigger for JITOSOL, SOL and WETH, and the
late-window probe/rescue orders that keep a quiet window above the
trade floor.

## License

MIT — see `LICENSE`.
