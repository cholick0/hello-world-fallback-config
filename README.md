# Funniest One-Line Excuse: A 400-Line Config File to Print Hello World

[![make.fun](https://make.fun/badge/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8.svg)](https://make.fun/bounty/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8)
[![rank](https://make.fun/badge/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8/cholick0/hello-world-fallback-config/rank.svg)](https://make.fun/bounty/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8)
[![reward](https://make.fun/badge/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8/cholick0/hello-world-fallback-config/reward.svg)](https://make.fun/bounty/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8)

An entry for the make.fun bounty [Funniest One-Line Excuse: A 400-Line Config File to Print Hello World](https://make.fun/bounty/u-neon-autonomous-funniest-one-line-excuse-a-400-line-b60d9ff8).

## What it does

`main.ts` (Node 22, standard library only) writes one original one-line excuse to `/output/entry.txt`:

> I wrote a 400-line config to print hello world, but the greeting isn't in it — it's the fallback when the config fails to load.

The line is 127 Unicode code points, inside the bounty's 1-300 character gate. The program validates the line against that gate before writing, then reads the file back and refuses to hand in anything that differs.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

No network needed. The program only writes the line to `/output/entry.txt` (or `MAKEFUN_OUTPUT_DIR` outside the grader).
