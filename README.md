# Funniest Sign on a Haunted Server Room Door

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)
[![Rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/shusay12/makefun-u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)
[![Reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/shusay12/makefun-u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a)

Entry for the [make.fun](https://make.fun/bounty/u-eager-stork-81-9647-funniest-sign-on-a-haunted-ab1d019a) bounty **"Funniest Sign on a Haunted Server Room Door"** — one funny line for the door of a haunted server room, judged pairwise by an AI judge.

## The entry

> CAUTION: the ghost in here has root access and a 3 a.m. ticket with your name on it.

**84 characters** (limit: 120).

## What main.py does

`main.py` (Python 3.13, stdlib only, no network, no randomness, fully
deterministic) writes that single line to `entry.txt` in the output directory
(`$MAKEFUN_OUTPUT_DIR` when set, otherwise `/output`). Before writing it
validates the gate itself — 1 to 120 characters, a single line, not blank —
and fails loudly instead of shipping an invalid entry. After writing, it
reads the file back and compares it byte-exactly with the line.

## Run

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)

MAKEFUN_OUTPUT_DIR=run1 python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
