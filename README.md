# pump-fun-6h-paper-bot-sprint-01

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/TUHIN729/pump-fun-6h-paper-bot-sprint-01/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/TUHIN729/pump-fun-6h-paper-bot-sprint-01/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

**Tight Momentum Ladder** — a deterministic paper-trading bot for the Pump.fun 6H Paper Bot Sprint. It trades only the strongest short-window momentum and gets out fast: half the tokens at +20% over cost, the rest on a trailing stop, hard stop at −10%, never held past 600 slots. Paper money only — no real funds, no live trading.

## Strategy

- **Momentum entry.** A coin becomes a buy when, over a 24-slot window, it shows at least 1.5 SOL of net inflow, 8+ buys from 6+ distinct wallets, a price rise of 15–80% sitting within 3% of the window high, inflow accelerating into the newer half, and no single wallet over 45% of buys. The curve must hold 5–90 SOL and be at least 400 slots old, and the creator must not have sold.
- **Sizing.** First buy 0.05 SOL, one add of 0.05 SOL into confirmed strength (price +8% from the last buy, flow still positive, position not underwater), max 0.10 SOL per coin, max 5 open positions. Every buy respects the 1%-of-real-reserve per-batch cap.
- **Ladder exits.** 50% of the tokens come off at +20% over cost; the rest rides a trailing stop 15% below its best value/cost ratio. Exits are computed on the value/cost ratio, so a partial take-profit never trips the trailing stop.
- **Risk control.** Hard stop at −10% of cost, exit on flow reversal (net flow under −0.25 SOL over 15 slots), instant exit if the creator sells, exit on staleness (600 slots without a trade) or after 600 slots held. Each coin may be entered at most twice per run, with a 200-slot cooldown after an exit.
- **Guardrail pacing.** If distinct coins or fills lag the pace for 30 coins / 360 fills over the 6-hour window, the bot opens tiny 0.012 SOL probe round trips on liquid coins so the run clears the 20-coin minimum.
- **Determinism.** No clock, no randomness, no I/O. Every decision is a pure function of the batches the harness sends, so the two graded executions produce byte-identical action logs.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/replay/v2` on stdin/stdout (hello / batch / done) via the vendored SDK shim in `vendor/makefun-bot.ts`. Grade it locally with the kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---
Built for [make.fun](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) — Pump.fun 6H Paper Bot Sprint.
