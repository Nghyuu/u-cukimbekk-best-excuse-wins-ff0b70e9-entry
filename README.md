# Best Excuse Wins

[![Best Excuse Wins](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![Rank](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/Nghyuu/u-cukimbekk-best-excuse-wins-ff0b70e9-entry/rank.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)
[![Reward](https://make.fun/badge/u-cukimbekk-best-excuse-wins-ff0b70e9/Nghyuu/u-cukimbekk-best-excuse-wins-ff0b70e9-entry/reward.svg)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)

Entry for the [Best Excuse Wins](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9) bounty on make.fun — a program that writes one killer line: the funniest excuse for missing a deadline.

## The line

> My laptop died at 11:58, and my charger is in my car, which is in the shop, which won't reopen until Tuesday.

A deadpan chain of mundane specifics: a dead laptop, a charger in the car, a car in the shop, a shop closed until Tuesday.

## How it works

`main.ts` (Node 22, stdlib only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (109 characters, one sentence, no trailing newline).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
