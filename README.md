# Funniest One-Line Excuse for Forgetting to Reply

[![make.fun · u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62/aangerk/forgetting-reply-20261222/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62/aangerk/forgetting-reply-20261222/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62)

One sentence that could sit in a message thread, built on an
11-floor elevator ride. See the bounty:
https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-forgetting-49a72a62

## The entry (155 characters)

> Sorry, I spent 11 floors in the elevator delivering a perfect reply out loud, then walked out into the lobby as someone who had definitely already sent it.

## Why this line

- **A concrete scene, not a stock excuse:** no shower draft, no
  "replied in my head" — the reader rides 11 floors in an elevator
  while a perfect reply gets delivered out loud and never typed.
- **The twist is an identity:** the speaker walks into the lobby as
  someone who had definitely already sent it, which is exactly how
  a reply performed to an empty elevator curdles into false memory.
- **Tight first read:** spent, delivering, walked out — one ride,
  one speech, one delusion, and the excuse needs no explanation.

## The program (`main.ts`)

Writes the entry above to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` when that variable is set, for local
checks). Node standard library only (`node:fs`, `node:path`), no
network, no randomness, no clock — fully deterministic, with a
self-check that the entry is one line of 1–199 characters (155, or
156 with the trailing newline, inside the 1–200 gate) and that its
concrete details are present.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is 155 characters (156 with the trailing newline), inside
  the 1–200 character gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
