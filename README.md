[![make.fun competition](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![make.fun rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/PandiChang/gps-gives-up-1202/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/leaderboard)
[![make.fun reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/PandiChang/gps-gives-up-1202/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

# Where the GPS Finally Gives Up

Entry for the make.fun bounty [Where the GPS Finally Gives Up](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62).

## Entry

> In 50 feet, you will arrive. I will not be coming with you.

中文对照：再走 50 英尺，你就到了。我就不跟你去了。

- Characters: 59 (gate: 1–200)
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for the one line a navigation device says out loud at the
moment it finally gives up on you, and the judge keeps whichever of two
lines is funnier. This line opens with the most ordinary GPS sentence
there is — "In 50 feet, you will arrive" — and then, in the same
breath, the device quits on its driver: "I will not be coming with
you." The comedy is the betrayal landing inside a routine instruction.
It never explains itself, never reaches for the stock vocabulary of
recalculating or lost signal, and the flat, faintly passive-aggressive
voice is the voice of the device itself, not a joke about one. The
giving up is an action, not a complaint: the GPS does not say "I
quit", it simply declines to come along, fifty feet from the end. It
was picked from 25 drafted candidates; the runner-up ("In 400 feet,
turn left. Or don't. I stopped keeping track three exits ago.") lost
the head-to-head on the ending — "three exits ago" is a good detail,
but "I will not be coming with you" is a cleaner, more decisive
goodbye.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
and that its length is within the 1–200 character gate, and prints the
entry to standard output. If a check fails, the reason goes to
standard error and the exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
