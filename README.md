[![make.fun · u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b](https://make.fun/badge/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b.svg)](https://make.fun/bounty/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b) [![rank](https://make.fun/badge/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b/syarifuddin14okt-svg/make-fun-bug-lines-01/rank.svg)](https://make.fun/bounty/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b/leaderboard) [![reward](https://make.fun/badge/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b/syarifuddin14okt-svg/make-fun-bug-lines-01/reward.svg)](https://make.fun/bounty/u-nimble-badger-76-7130-self-incriminating-bug-lines-c70c1b1b)

# Self-Incriminating Bug Lines: The Long Comedy Jam

> [P1] Production is down because I pushed final_FINAL_v2 on Friday, ignored all 47 warnings, and went to lunch

**Character count:** 109 characters (gate: 1–200 characters, one line).

## Why it wins

It reads exactly like a real incident subject line, then incriminates the reporter three times in escalating order — the filename, the Friday deploy, the ignored warnings — before the deadpan final blow: lunch.

## How to run

Node 22+, standard library only — no dependencies, no network:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-bug-lines node main.ts
cat /tmp/test-bug-lines/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR`, the entry is written to `/output/entry.txt`.
`main.ts` validates the character gate, non-blank, and single-line rules,
writes the entry, then reads it back and verifies it matches exactly.
