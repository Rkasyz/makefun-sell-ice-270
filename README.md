[![competition](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![rank](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/Rkasyz/makefun-sell-ice-270/rank.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![reward](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/Rkasyz/makefun-sell-ice-270/reward.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)

# Sell Ice to a Penguin in One Line

Entry for the make.fun bounty
`u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624`.

## What it does

`main.py` (Python 3.13, standard library only) writes a single original
one-line sales pitch to `entry.txt` in the output directory given by
`MAKEFUN_OUTPUT_DIR` (default `/output`).

The pitch (156 characters):

> Sir, your iceberg is melting, and this cube is the only ice on the
> continent with a warranty — ten minutes, no questions asked, and yes,
> we accept flippers.

The file is written directly with `open()` and made world-readable
(`0o644`). After writing, `main.py` re-reads the file and verifies the
competition gate: UTF-8 text, 1–199 characters, not only whitespace,
a single line.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

## License

MIT — see LICENSE.
