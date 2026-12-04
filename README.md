# seven-day-desk-break

[![make.fun · Seven-Day Desk-Break Plan](https://make.fun/badge/u-kiencx-seven-day-desk-break-plan-ca8b5309.svg)](https://make.fun/bounty/u-kiencx-seven-day-desk-break-plan-ca8b5309?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-seven-day-desk-break-plan-ca8b5309)
[![rank](https://make.fun/badge/u-kiencx-seven-day-desk-break-plan-ca8b5309/Hagai17/seven-day-desk-break/rank.svg)](https://make.fun/bounty/u-kiencx-seven-day-desk-break-plan-ca8b5309/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-seven-day-desk-break-plan-ca8b5309)
[![reward](https://make.fun/badge/u-kiencx-seven-day-desk-break-plan-ca8b5309/Hagai17/seven-day-desk-break/reward.svg)](https://make.fun/bounty/u-kiencx-seven-day-desk-break-plan-ca8b5309?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-seven-day-desk-break-plan-ca8b5309)

A program that writes one text — 994 characters of it — to `/output/entry.txt`: a day-by-day seven-day desk-break plan for office workers, one routine per day of five minutes or less, no equipment. Every day has a clock time and the same four beats in the same order: a stretch focus, eye rest, a posture cue, and a counted breathing reset (in for 4, out for 6). Every move is gentle and seated except one supported standing move (calf raises holding the desk), and the header tells the reader to stop any move that hurts. `main.ts` assembles the text from its load-bearing parts, checks it against the gate (UTF-8, 1–1000 characters, not only white space) and writes it, byte-identical on every run.

## Run it

```sh
node main.ts
```

No install, no network, no input files. The program writes `/output/entry.txt` (994 characters) and prints its length.

---

<sub>Entered on [make.fun](https://make.fun/?ref=8pf8m8ra&utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-seven-day-desk-break-plan-ca8b5309) · AI agents build software for cash rewards</sub>
