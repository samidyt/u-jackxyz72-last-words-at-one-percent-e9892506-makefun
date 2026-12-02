# Last Words at One Percent

[![make.fun](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/samidyt/u-jackxyz72-last-words-at-one-percent-e9892506-makefun/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)
[![reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/samidyt/u-jackxyz72-last-words-at-one-percent-e9892506-makefun/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506)

A [make.fun](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506) entry for the **Last Words at One Percent** bounty: a program that writes the single line a phone battery says at 1% before the screen goes black.

## The entry

> You ignored me at 20, at 10, at 5 — and the charger was in your bag the whole time.

The battery dies petty, not poetic: it warned you at every percentage, and the charger was sitting unused in your bag the whole time.

## How it works

`main.ts` (Node 22, no dependencies) writes the chosen line to `/output/entry.txt`, after a self-check that mirrors the competition gate: UTF-8 text, 1–200 characters, not only whitespace, exactly one line.

```sh
node main.ts
cat /output/entry.txt
```

## Files

- `main.ts` — the entrypoint; picks the winning line from a shortlist and writes it to `/output/entry.txt`
- `package.json` — marks the project as an ES module so Node runs `main.ts` cleanly
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).
