[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/c6mnxczqw8-beep/makefun-pngsqueeze-20261128/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/c6mnxczqw8-beep/makefun-pngsqueeze-20261128/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

# Squeeze screenshots into the smallest PNG — entry

A lossless PNG re-encoder (`main.ts`, Node's built-in modules only). For
each screenshot it screens every lossless form — a palette (two entry
orders) when the image holds at most 256 colours, grey / grey+alpha / RGB
/ RGBA otherwise, a tRNS key when one transparent value keys the alpha
away — under several filterings (each fixed filter, per-row minimum
signed sum, per-row fewest distinct byte pairs), weighs each candidate by
a level-6 zlib stream, then re-weighs the best two at level 9 under two
strategies and writes the smallest PNG. Every decoded pixel, a fully
transparent pixel's colour included, is exact. On the kit's practice set
it writes every instance smaller than the scale compressor's own file
(score ≈ 702,000 against the house baseline's fixed-Paeth encoding).
