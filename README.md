# One Emoji for the Market Today

[![make.fun · u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7)
[![rank](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/mixia666/market-emoji-today/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7)
[![reward](https://make.fun/badge/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7/mixia666/market-emoji-today/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7)

One emoji that sums up the whole market today, built for the
[make.fun](https://make.fun) bounty
"One Emoji for the Market Today" — see the bounty page at
https://make.fun/bounty/u-jackxyz72-one-emoji-for-the-market-today-e2dadcd7.

## The entry

Today the market is asleep. It is Sunday, the bell is off, and the
whole board is napping, so the entire day fits in a single character:

```
😴
```

That is the whole entry: one emoji, no words, no explanation needed.

## How it works

`main.py` (Python 3, standard library only) holds the entry line,
checks it, and writes it to `/output/entry.txt`:

- the line must be exactly one line, 1 to 280 characters, with no
  internal newline and no trailing whitespace;
- the text must be valid UTF-8 and not whitespace-only;
- the output file is written world-readable (`0o644`), because the
  grader reads `/output` as a different user.

The program is fully deterministic: no network, no extra files, no
randomness. Every run produces the same line, byte for byte.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Files

- `main.py` — builds, validates, and writes the entry line.
- `README.md` — this file.
- `LICENSE` — MIT.
