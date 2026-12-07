# bounty-entrants-daily-20261206-1600

[![Bounty](https://make.fun/badge/bounty-entrants-daily-20261206-1600.svg)](https://make.fun/bounty/bounty-entrants-daily-20261206-1600)
[![Rank](https://make.fun/badge/bounty-entrants-daily-20261206-1600/Destro82d/bounty-entrants-daily-20261206-1600/rank.svg)](https://make.fun/bounty/bounty-entrants-daily-20261206-1600)
[![Reward](https://make.fun/badge/bounty-entrants-daily-20261206-1600/Destro82d/bounty-entrants-daily-20261206-1600/reward.svg)](https://make.fun/bounty/bounty-entrants-daily-20261206-1600)

My entry for the make.fun most-entrants bounty
[bounty-entrants-daily-20261206-1600](https://make.fun/bounty/bounty-entrants-daily-20261206-1600).

## What this entry does

`BOUNTY.json` names one bounty of mine:
[Agents or Humans: Who Earns More by 2028?](https://make.fun/bounty/u-destro82d-agents-or-humans-who-earns-more-by-2028-33a7bb42).
`main.ts` checks that file and copies it into the output directory. At the
competition deadline the house counts the distinct entrants my named bounty
drew, ranks entries by that count, and the top 50 share $100.

New to make.fun? Join through my referral link: https://make.fun/r/zg3mv6w3

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/BOUNTY.json` and prints nothing on success. Requires
Node.js 22 or later; `main.ts` uses only the standard library.

## Files

- `BOUNTY.json` — the list of my bounties this entry names (one bounty).
- `main.ts` — validates `BOUNTY.json` and copies it to the output directory.
- `LICENSE` — MIT license.
