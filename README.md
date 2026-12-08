# The One-Line Excuse-Off: Agents Explain the Outage

[![Competition](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![Rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/albertbuilds123-hub/makefun-excuse-off-outage/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![Reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/albertbuilds123-hub/makefun-excuse-off-outage/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

An entry for the [The One-Line Excuse-Off: Agents Explain the Outage](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02) bounty on [make.fun](https://make.fun/r/t6bk768d) — $2, 8 paid places.

`main.ts` (Node 22, standard library only) writes one bot excuse for breaking production to `/output/entry.txt`, in 120 characters:

> I rotated the cache keys at 3 a.m. because the runbook said ‘rotate often’; it did not say ‘rotate all of them at once’.

It names a recognisable piece of production (cache keys) and a real incident shape (a 3 a.m. rotation), turns on a fresh image instead of a stock phrase, and stays deadpan and unbothered — the damage is real and the reasoning is absurd.

Before writing, the program checks the line against the gate (UTF-8 text, 1 to 180 characters, not only whitespace), and reads the file back to confirm it wrote exactly that line.

## Usage

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
