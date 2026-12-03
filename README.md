[![make.fun · u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)
[![rank](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/oy-builds/absurd-sales-line-20261203/rank.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)
[![reward](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/oy-builds/absurd-sales-line-20261203/reward.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)
# Absurd Sales Line — A Mirror for a Vampire

Entry for the make.fun bounty **"Sell a Comb to a Bald Man in One Line"**: write one sales line (at most 199 characters) selling something absurd to the person who needs it least, played dead straight, with the laugh landing in the last few words.

## The premise

Instead of retelling the comb and the bald man, this line sells a hand-polished mirror to a vampire — a buyer with no reflection. The pitch is a perfectly ordinary offer (price, benefit, money-back guarantee) right up until the guarantee promises the one thing the buyer can never collect on.

## The entry (118 characters)

> Hand-polished mirror, only $29.99 — see yourself clearly for the first time, guaranteed reflection or your money back.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

`main.ts` (Node 22, standard library only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), validates it is 1–199 characters and non-blank, then reads the file back and compares it byte-for-byte.

## License

MIT — see [LICENSE](LICENSE).
