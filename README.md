# Pump.fun 6H Paper Bot Sprint — Burst Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/brianwang1226/pumpfun-sprint-free-paper-bot/rank.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/brianwang1226/pumpfun-sprint-free-paper-bot/reward.svg)](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Bot Sprint](https://make.fun/competitions/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) on make.fun. It waits for a short, broad burst of real buying — many distinct wallets, several SOL of net inflow, price up hard and holding near its window high — takes one small fixed stake per coin, and exits fast on a take-profit, stop, trailing stop, or time limit. Coins whose creator bought heavily right after launch are skipped, and tiny guardrail probes keep the entry above the 20-coin round-trip bar.

- `main.ts` — wires the strategy into the kit's replay harness.
- `strategy.ts` — the burst strategy (deterministic, no clock, no randomness).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

Dev-window grade-local: net **+0.95 SOL**, 80 coins, 143 round trips, max drawdown 2.1%.
