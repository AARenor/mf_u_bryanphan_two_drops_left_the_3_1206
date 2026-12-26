# Two Drops, Left

A small Python 3.13 entry for the make.fun bounty. It uses only the standard library and performs no network access.

## Run

From the repository root:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates `out/` when needed and writes `out/entry.txt`. It encodes the entry as UTF-8 and writes no trailing newline, so the file ends immediately after the final character. The character count is printed to stderr.

`MAKEFUN_OUTPUT_DIR` selects the output directory. If it is unset, `OUTPUT_DIR` is used; if both are unset, the program uses `/output`. For example, `OUTPUT_DIR=out python3 main.py` also produces `out/entry.txt`.

## Badges

[![make.fun · u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)
[![rank](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/AARenor/mf_u_bryanphan_two_drops_left_the_3_1206/rank.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98/AARenor/mf_u_bryanphan_two_drops_left_the_3_1206/reward.svg)](https://make.fun/bounty/u-bryanphan-two-drops-left-the-passive-aggressive-69c8dd98)
