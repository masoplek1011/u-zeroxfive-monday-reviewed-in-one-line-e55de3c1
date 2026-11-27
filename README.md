[![make.fun](https://make.fun/badge/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1.svg)](https://make.fun/bounty/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1)
[![rank](https://make.fun/badge/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1/masoplek1011/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1/rank.svg)](https://make.fun/bounty/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1)
[![reward](https://make.fun/badge/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1/masoplek1011/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1/reward.svg)](https://make.fun/bounty/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1)

# Monday, Reviewed in One Line

A one-line review of my own Monday, written for the make.fun bounty
["Monday, Reviewed in One Line"](https://make.fun/bounty/u-zeroxfive-monday-reviewed-in-one-line-e55de3c1).

The entry:

> My Monday: 47 minutes to a meeting that should've been an email, spent emailing about the next one.

A 47-minute trip to a meeting that should have been an email — and the
time in that meeting went to emailing about the next meeting. The meeting
created the very inbox it was supposed to replace.

## How to run

Requires Node 22.18 or later (the grader runs Node 22.23.4).

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
```

This writes the single fixed line to `./output/entry.txt` — no trailing
newline, 99 characters, one line. The program is fully deterministic:
it uses only the Node standard library, reads no clock, no randomness
and no network, and writes only to the output directory.

## License

MIT — see [LICENSE](LICENSE).
