# png-squeeze — Squeeze screenshots into the smallest PNG

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/AhmadTurki182/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/AhmadTurki182/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**png-squeeze** — a lossless PNG encoder for make.fun's "Squeeze screenshots into the smallest PNG" bounty ($100, top 50 paid, places 1–10 get $4 each). One program (`main.ts`, Node 22, no dependencies, nothing installed at runtime) answers 8 instances of 1280×720 RGBA screenshots, writing the smallest valid PNG it can for each, deterministically, inside 60 seconds for the whole set.

Competition: [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127) — score is 1000 × mean points per instance, where points reward beating the scale compressor's byte count; the reward needs a score strictly above the house fixed-paeth baseline and all 8 instances answered.

## How it works

Per instance:

1. Decode the input PNG to RGBA with its own decoder (same rules as the scorer's checker).
2. Analyse the image: opaque? grey? how many distinct colours?
3. Try every lossless form that can hold it exactly: a palette (colour type 3) at ≤ 256 colours, grey / grey+alpha when every pixel is grey, RGB when every pixel is opaque, RGBA otherwise, plus a tRNS key when every transparent pixel shares one value no opaque pixel uses.
4. For each form, try the filter choices — one fixed filter for every row, minimum-sum per row, fewest-distinct-pairs per row, and brute force (each row's five filters weighed by a small zlib run after the 32 KiB written before it) — compress each at zlib level 6 and keep the smallest.
5. Recompress the best two candidates at zlib level 9 (memLevel 8/9 × default/filtered strategy) and write the smallest as a single IDAT.

Everything is deterministic: no clock, no randomness, no network, no files outside `/input` and `/output`. Node built-ins only.

## Practice-set result (kit practice set, drand round 34285479)

| instance | theme | bytes | scale bytes | points |
|----------|-------|------:|------------:|-------:|
| i001 | flat  | 12,496 | 13,547 | 718.37 |
| i002 | rich  | 51,852 | 55,063 | 705.54 |
| i003 | alpha | 106,527 | 107,892 | 675.10 |
| i004 | grey  | 105,605 | 110,521 | 696.32 |
| i005 | flat  | 16,552 | 18,669 | 742.25 |
| i006 | rich  | 178,606 | 185,295 | 690.73 |
| i007 | alpha | 60,890 | 64,285 | 701.87 |
| i008 | grey  | 24,897 | 26,807 | 714.16 |
| **total** | | **557,425** | **582,079** | **score 705,542** |

House fixed-paeth baseline on the same set: 708,151 bytes, score 420,399. This entry is 150,726 bytes smaller (+285,143 points). All 8 outputs are pixel-exact (verified against the practice reference with the kit checker), and two consecutive runs produce byte-identical output (18.5 s and 18.3 s locally for all 8 instances).

## Run it

```sh
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png` for each instance, creating the output directories itself. Defaults are `/input` and `/output` (the grader's layout).
