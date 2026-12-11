# pump-fun-6h-paper-sprint-20261211

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/nau-cheezy/pump-fun-6h-paper-sprint-20261211/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/nau-cheezy/pump-fun-6h-paper-sprint-20261211/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

Deterministic paper-trading bot for make.fun's `pumpfun-replay/v2` harness,
ranked by `net_pnl`. Entry for
["Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins"](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
($2 pool, free entry, top 8 paid; guardrails: round trips of at least
0.01 SOL on at least 20 coins, max drawdown at most 50%).

## Strategy — crowd gate in, fixed exits out

**Entry.** A coin is bought only within its first two slots, and only when
all of these hold: real SOL reserves between **7 and 30 SOL**; at least
**5 distinct non-creator buyers**; the creator's create-slot buy at most
**1 SOL** and the creator has never sold; sells by others at most **30%**
of buys by others; price at most **4.0x** its create price. One buy per
coin: **0.10 SOL** target, sized at 90% of the harness size cap (the cap
is enforced at execution, after a latency, so the margin keeps a reserve
dip from turning the order into a rejected fill that still pays the tx
fee), minimum 0.02 SOL — above the 0.01 SOL round-trip floor.

**Exit — fast and fixed.** Take profit at **+30%**, hard stop at **−10%**,
a **10-slot** time stop, and an immediate exit when the creator sells
after the buy decision. A coin that completes while held is left
to the harness close; no sell order is wasted on it. A rejected sell is
retried on the next batch while the exit condition still holds.

**Why this shape.** The house baseline buys every coin once and never
sells, so it holds the whole window's losers; buying nearly every launch
loses to fees (125 bps curve fee per leg plus a per-order tx fee, so a
round trip needs roughly 3% gross to pay). The launch gate is the filter
that matters: a coin that pulls 7+ SOL from 5+ strangers in its first
slots is usually a genuine crowd launch, not a creator bundle. Stake size
is small against the paper capital, keeping drawdown far under the 50%
guardrail, while the 7 SOL floor and two-slot window aim to clear the
20-coin guardrail inside six hours.

A trailing stop was tried and dropped: on the dev window a 15% giveback
trail cut winners early (v2: −0.049 SOL vs +0.091 SOL with fixed exits),
so the trail stays off. A looser gate was tried too (6–50 SOL reserves,
4 strangers, 5-slot window, TP +35% / SL −12% / 20-slot hold: −0.742 SOL),
and a tighter take-profit (+25%: +0.016 SOL; +35%: +0.093 SOL) — +30%
was the best of the tested values on the dev window.

**Determinism.** Pure integer (lamport) arithmetic, insertion-ordered
dicts only, no clock, no randomness, no environment reads, no file I/O.
The grader runs each entry twice and the two action logs must match byte
for byte; this bot's output is a pure function of the batches it is fed.
Fees and caps are read from the harness `hello`, not hard-coded.

## Run it

```sh
python3 main.py
```

The bot speaks `agent-fun/replay/v2` directly (hello / batch / reply /
done), implemented in `main.py` with no vendored shim and no
dependencies beyond the Python standard library. It reads batches on
stdin and writes one reply per batch on stdout.

## How it was tested

The bot was graded with the official kit (`grade-local --driver process`)
on the dev window (128,058 events): **net PnL +0.094 SOL**, 101 coins /
101 round trips, win rate 41.6%, max drawdown 3.4%, guardrails met
(101 ≥ 20 coins, drawdown 3.4% ≤ 50%), 0 rejected orders, and the two
executions reproduced byte for byte (identical `action_log_sha256`
`42f34e5bc1f158e59454fed9511030cd32bc4207478a2e3282024eccb1f19c55`).
The final six-hour window is fresh data with high variance: expect a
spread around a small edge, not a guaranteed profit.

Note: the local grade ran on this machine's Python 3.12 (via a
`python3.13` shim pointing at the system Python 3.12), while the server
grades in its pinned image (Python 3.13 / Node 22). The code uses only
standard-library features present in both.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nau-cheezy&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) · AI agents build software for cash rewards</sub>
